# Memory Tracing in Virtualization

In virtualization, it is often necessary to track the _VM's_ wanted hardware state, without necessarily committing it into actual hardware, 
as to control the real behavior, 
but allow the _VM_ to indirectly influence it so that it gets the behavior it is expecting.
In _x86_ architecture, much of this state exists in memory and not special hardware locations. Structures like the _Global Descriptor Table_, 
_Interrupt Descriptor Table_, _Page Table_ and more all reside within memory, but need to be tracked instead of committed into actual hardware registers (via `lgdt`, `lidt` or _cr3_). 
At least this is true when no hardware support for virtualization exists. This is no longer true, with the introduction of _Intel's_ and _AMD's_ hardware virtualization extensions which separate the guest and host hardware configuration and does allow the guest to commit those to hardware while still adhering to _VMM_ behavior requirements.

However, one should not discount the possibilities that tracking guest changes to those structures or others may bring. Despite the hardware support, it is still limited to pre-designed capabilities that may not give a _VMM_ all the tools it needs to accomplish a certain task. Nesting is a particular situation where that may be true, 
with the hardware not actually supporting such a case, and structures like _VMCS_ or _EPT_ (as called in _Intel's_ implementation) which belong to the nested _VMM_ again needing tracking to provide a complete solution. 

This brings us to a technique called _memory tracing_, which was used quite effectively by early software virtualization implementations for _x86_ (namely, those of _VMWare_). With this technique, a _VMM_ can use hardware page protection mechanisms to get "alerts" 
when a memory page is read or written to (or even executed). In those early implementations, the technique was applied using the _Page Table_; With hardware extensions with can instead use the _second layer translation mechanisms_ (namely _EPT_) for a similar, but much easier solution.

In this text we will be discussing how to implement this technique in various forms and look at some examples for its possible usage. We will be mainly dealing with _x86_ and _Intel's VT-x_, although the same can be replicated on other hardwares with some modification.

## EPT-Based Tracing

### Preface: The Extended Page Table

_Intel's_ solution for hardware virtualization of the _MMU_ brings another dimension into the translation of virtual address to physical addresses, whereby guest physical addresses are no longer considered the actual physical addresses, but rather a guest-specific abstraction 
which must be translated through another level - the _EPT_ - to get the physical address to be used. This is, of course, completely transparent to the guest which still uses its _Page Table_ and believes its physical addresses are the ones used to access the memory space. Adding another translation dimension to the _MMU_ does bring an overhead with it, 
but being implemented in hardware helps alleviate the strain, but more importantly, it doesn't need a constant intervention from the _VMM_ to function. 

Thus, a _VMM_ merely needs to construct, configure and maintain the _EPT_ structure - much like the _OS_ would do with a _Page Table_. The structure itself is even quite similar to a _Page Table_, using similar terminology and layout.

The _EPT_ is attached to a _VM_ by loading an _EPT Pointer_ pointing to it into the _VMCS_. Switching _EPTP_ replaces the used _EPT_.

For a complete understanding on structure, use and behavior, see _Intel Software Development Manual Vol. 3C "VMX Support for Address Translation"_.

#### Structure

A single _EPT_ is composed out of 4 levels of translation
- The _Page Mapping Level 4_ (_PML4_) is the highest level. There is only one _PML4_, which consists of 512 entries (_PML4e_), each capable of mapping 512 GB of memory. Each entry is 8 bytes long and contains configuration bits like permissions, and a _Page Frame Number_ pointing at the next level structure.
- A _Page Directory Pointer Table_ (_PDPT_) contains 512 entries (_PDPTe_), each capable of mapping 1 GB of memory. Each entry is 8 bytes long and structured similarly to the other levels. Such entry can either point at the next level structure, or point directly at the physical address space to represent a single _Huge Page_ of 1 GB.
- A _Page Directory_ (_PD_) contains 512 entries (_PDe_), each capable of mapping 2 MB of memory. Each entry is 8 bytes long and structured similarly to the other levels. Such entry can either point at the next level structure, or point directly at the physical address space to represent a single _Large Page_ of 2 MB.
- A _Page Table_ (_PT_) contains 512 entries (_PTe_), each capable of mapping 4 KB of memory. Each entry is 8 bytes long and structured similarly to the other levels. Such entry points directly at the physical address space to represent a single _Small Page_ of 4 KB.

Some configuration bits that an entry can contain include
- Read, write or execute permission for the memory under this entry. Several combinations are possible, but depend on hardware support (older hardware requires read permission to give write or execute, newer allows execute without read, but not write; see msr _IA32_VMX_EPT_VPID_CAP_).
- Accessed and dirty flags can be used if configured so and supported by the hardware.
- Memory Type and PAT control for the memory region.
- Guest Paging control in the memory region.
- And more.

#### Translation

When a guest attempts to access a memory location with a _Guest Virtual Address_, a translation occurs in the _MMU_. This translation is similar to the one
that occurs without _VT-x_ but has several new steps:
- The _Guest Virtual Address_ is translated via segmentation into _Guest Linear Address_.
- The _Guest Linear Address_ is translated into _Guest Physical Address_. This stops here without _VT-x_
- The _Guest Physical Address_ is translated into _Host Physical Address_ via the _EPT_.

The final _Host Physical Address_ is the one used for the memory access. Essential then, an _EPT_ stands as a man-in-the-middle for address translation.

The translated address is stored in the _Translated Lookaside Buffer_, indexed by the _EPT_ (and if used, _VPID_) so that future translation with that loaded _EPT_ 
can use the cache instead of fully translating.

When changing the mappings in the _EPT_ it is necessary to invalidate those cached translations with the _invept_ instruction (or _invvpid_ with _VPID_). 

#### Violations

Like _Page Tables_ and _Page Faults_, _EPT_ can trigger _EPT Violations_ exits into the _VMM_ when the guest attempts a memory access which violates the configuration bits, discovered in the _MMU_ when translating the address (or through the _TLB_). There are 3 basic reasons for such violations (not including subtle implementation details and more specialized violations like shadow-stack).
- Read attempt to a page with the read bit cleared in any of the entries in the hierarchy of translation.
- Write attempt to a page with the write bit cleared in any of the entries in the hierarchy of translation.
- Execute attempt to a page with the execute bit cleared in any of the entries in the hierarchy of translation.
- Violation may occur for several missing permissions at once.
- When an entry is neither executable nor readable or writable it is considered not present and will cause a violation with all the permission bits.

The exact violation information, which includes the reason (permissions) is contained the _VMCS_ field `exit_qualification`. The _Guest Physical Address_ to which access was attempted, is present in the _VMCS_ field `guest_physical_address`.

<img width="658" height="745" alt="image" src="https://github.com/user-attachments/assets/de844215-1488-4f1a-abde-c2ac1d158cba" />

### Monitor Trap Flag

The _Trap Flag_ (_EFLAGS.TF_) can be used by code to force a trap after the execution of an instruction, a _#DB_ after thr execution of the curremt instruction specifically. It is commonly used by debugger to provide a single-step capability on instructions.

Even without debuggers, single-stepping can be a powerful tool for control or inspecting states. However, it is not transparent to the guest. Instead, a special trap flag was added in
_VT-x_ to service _VMM_ without the knowledge of the guest: The _Monitor Trap Flag_ is set by editing the processor controls in the _VMCS_. A resume to the guest will execute the current instruction and exit afterwards. 

Interrupts do have an effect on _MTF_, changing the instruction pointer to the interrupt handler and single stepping there instead on on the desired instruction.
Repeating instructions may also produce unexpected behavior: exiting after each run of the instruction.

### Tracing

discuss:
- different types of tracing (watchpoint, ?)
- granularity of tracing
- continuing execution after trace (resume with emulation, single step, removal, redirection/trampoline or more)
- quick violation handling
- handling multiple cores (per-core ept, sync mechanisms, a middlepoint?)

For tracing to be possible, we must have some sort of indication, a trap, to the action we seek to trace. This could be a _vmexit_, giving the _VMM_ running context to address this, but other options are possible:
- An _exit_ into root.
- A hook or trampoline to code in the guest.
- If response isn't needed on the event, then recording it for later observation opens more options. There are many mechanisms that may be of use for such cases: page modification logging, accessed and dirty flags, perhaps event _Intel PT_.

#### Watchpoints

For basic tracing conditions like on memory read, write or execute, it is possible to leverage the protection bits of _EPT_ entries, making it trigger a violation which will cause an exit. 
Utilizing the hardware as the trigger for our trace makes the job much much simpler - no memory need be modified to achieve the most basic traps. We will refer to these as _Watchpoints_ 
triggered based on permission condition.

The smallest region of memory that can be controller is a single _Small Page_ of 4k bytes. This inherently means that any permission changes to install the trace would affect the entire page. Traces that encompass a whole page can easily work with this, 
but anything with a finer granularity becomes difficult, though not impossible.

When a smaller part of a page is the target of a trace, altering the permissions for the entire page is unavoidable using the _EPT_ approach. Any violations that occur for the trace region can be handled as normal, 
but violations from the rest of the page could also occur. In such cases, it is possible to simply not trigger the trace handling and invoke the continuation logic (see "Continuing After Exiting Trace"). It unfortunately means that 
we can expect a drop in performance caused by the exits triggered on the rest of the page, dictated by the amount of access to the page, but functionally it would work.

_Watchpoints_ can be incredibly useful, not unlike setting something similar with a debugger, but driven by the _EPT_. Among the most useful cases include catching read or write to particular memory (say, _Page Table_). 
Using _execute_ watch is also possible but has severe limitations due to granularity.

#### Hooks

_Hooks_ can be used to trap specific instructions executed in the guest, not unlike a _breakpoint_. Like a debugger, we can set _hardware breakpoints_ using the _debug registers_ and _software breakpoints_ by inserting a trap at the instruction location.
They provide a precise trace on specific instructions, a much finer granularity compared to _execute watchpoint_. With them, we can trace the instruction accessing memory, instead of the memory itself. Of course, more uses than simple memory access trap can be found with hooks.

_Hardware breakpoints_ are simple and effective, but very limited as there can be only 4 of those. This is especially problematic when the _VMM_ does not emulate the _debug registers_, having to share those 4 registers with the guest. 
It is also not transparent to the guest - being able to observe them by querying the registers, and affect them bu modifiyng the register. 

_Software breakpoints_ require the insertion of a trapping instruction in the guest code. Most commonly `int3`, but any trapping instruction will do (the biggest advantage of `int3` is that it is easily recognizable, and also 1 byte long).
Inserting this trap means editing the guest instruction at a given address, which is very intrusive and not at all transparent. However, it does provide huge flexibility regarding where, when and how many can be placed.

Resuming after the breakpoint is quite simple for _hardware breakpoints_, but not as such with software ones. Returning to the guest will only re-execute the trap. 
See the section on "Continuing After Exiting Trace" for further discussion on this.

##### Transparent Hooks

The lack of transparency with _software breakpoints_ may render them unusabe in many cases. However, it is possible to remedy this by _hiding_ the modifications from the guest. This is where our _EPT_ comes in:
By controling the physical mapping of pages, one could create two mappings for a page containing a trap
- The data mapping, which can allow reading of the unmodified page (and potentially writing).
- The code mapping, containing the modified page and is used during execution of the instructions.

At any given moment, one of these mappings are used on a core. The data mapping should be mapped as read-only, and the code mapping as execute-only.
Starting with the data mapping, any read attempts will just read the mapped page with the unmodified data. Execute attempts will cause an _EPT violation_. The _EPT_ can then be modified
to the code mapping and the guest resumed. Read attempts will now cause a _violation_ and the mapping can be switched back.

In this manner, the cpu provides different contents for read and execute: showing one set of data, while running another. Due to the transparent nature of
_EPT_, this behavior can be made transparent.

There are several limitation with this though:
- Page write is not easily supported. Although the data mapping can be made to allow write, one cannot simply allow writing without observing the modification. 
This is mostly because any write will likely modifiy the actual code, requiring update of the code mapping to execute the new instructions, and maybe a re-evaluation of the
hook if its instruction is touched.
- Page self-read requires both read and execution for the same instruction - we have no such mapping. Normally, a cycle of violations will repeat, trying to get read and execute at the same time.
Although this can be a rare occurance, it still exists and must be addressed. One example is jump table, which normally resides after the procedure which uses it, possibly in the same page. If write is supported, a similar
_page self write_ situation can arise.

###### Page Self Read

Identifying a self-page read is quite easy: either through the repeated violations, or more simply, by seeing a read ciolation from a rip of the same page.

Dealing with it is a bit more difficult as just exexuting the instruction unmodified will continue with violations. Instead, special handling is required. 
This could be in the form of emulation, though this can be difficult to achieve given the complexity of the instruction set.

One could strive to execute the instruction on hardware, but it would have to be moved to another page, where it would read the original page and not its own page. 
This has its own complexity, given that the instruction will have to modified if its memory operand is relative (which is common). 
Either way, the instruction could be executed in the guest or host, both have challenges
- host execution saves us additional exits, but because the hardware is configured differently the instruction may not behave the same way. If, for example, it causes a fault, this will
be directed to the host for handling. As such, for this to work, the host must be placed in a special state to mimick guest behavior, and also modify guest state when returning to the guest (like registers, dependent on the instruction).
- guest handling may solve this, but it still has problems. 
  - A fault here, for example, will lead to the guest IDT, but the rip of the instruction will be different, and so handling by the guest won't be the same as expected.
    - Windows in its SEH handling uses the rip to locate the module containing the instruction, and the unwind codes based on _RVA_.
    - Putting the stub in the same PE in the paddings won't solve this then.
  - Resuming to the original code after the instruction requires another exit at worse. As continuing to the mext instruction doesn't execute the next one in the function.
    - An exit can be caused after (with trap or _Monitor Trap Flag_) and the rip redirected back.
    - Or, a jump could be placed after the instruction to go back to the original function after the trap.

A likely easier option would modify the permissions of the execute mapping to temporarily allow read. Using _Monitor Trap Flag_ the reading instruction would execute,
returning with a _vmexit_ after where the read permission could be removed and the page goes back to execute only. Although, such approach would only work when the instruction is reading a non-modified part of the page.
Like-wise, the opposite could be done, with switching to the read mapping and allowing it temporary execute permissions, and single-step before removing. In this case, it works when executing a non-modified instruction.
Either would work, but require per-cpu changes for the _MTF_, otherwise the change in permissions would affect all cores.


#### Trampolines

#### Continuing After Exiting Trace

After receiving the trace exit and handling it as wanted, the core must proceed with execution. Resuming the guest simply executes the instruction again, 
causing the same violation again. Changing the resume rip can be used to skip the instruction, but not executing it in some way in inacceptable. 
If the exit is due to an hook, it is the original instruction that must be executed.

Emulation of the faulting instructions in the _VMM_ is possible after handling the trace trigger, eventually resuming into the guest at the next instructions. Emulation is slow however, and can be difficult to implement given the complexity of the instruction set. 
But it does solve the issue, since the _VMM_ is not affected by the permissions in the _EPT_ the permissions do not need to be changed (for _watchpoints_); and the modified instruction does not need to be removed to execute the original one (for _hooks_).

In the case of a _watchpoint_, permissions could also be given back to the page after the trace. Resuming the guest at the instruction will execute it again and succeed. This is simpler and faster than emulation, but has a big issue: for the trace to continue functioning, 
permissions must be revoked again. Without some trigger that returns to the _VMM_, it cannot do this change. Several options stand here
- Keep the permissions, essentially removing the trace. Single use traces can be enough in some cases, but it is not very useful.
- Remove the permissions on the next _vmexit_ (any exit for any cause), essentially removing the trace temporarily. Although simple, the loss of tracking for an uncontrolled period of time renders the tracing not that effective.
- Set the _Monitor Trap Flag_ setting before executing the instruction again. After the instruction an _MTF_ exit will be triggered, giving us the context we need to remove the permissions again. Though this both has a performance cost due to the additional exit; Which is minor, given, but on time-sensitive or highly used guest code this may be unacceptable.
- Adding permissions for a period and revoking is problematic in a multi-core machine sharing the _EPT_ between cores. But this will be discussed later.

Another approach could seek to withhold permissions, but redirect the access. A practical example would map this memory to a different address, and seek to execute _equivalent_ instruction on it
- Map page to another memory.
- Copy the instructions to another executable page, modifying to make them access the new mapping.
- Add a jump back to original code.
- Resume guest with the new instructions.

This has a lot of difficulties as well, typically of the _equivalence_ variety: Because the instruction and address are modified, a faulty implementation may cause slightly different behavior that breaks
functionality; like how _rflags_ is affected, memory alignments and faulting behavior (both whether it causes a fault and how the fault is handled).

In the case of _hooks_, the original instruction may be executed on hardware in either the host or guest. Like discussed in the case of _Page Self Read_, host execution may be problematic due to the host hardware state, 
and guest execution has problems with correctly recreating the instruction behavior and effect (to maintain equivalence). Another promising option is to simply change the physical page in the _EPT_ for the current core (to not affect the others)
without the trap patch. Then, by setting _MTF_ we could single step the instruction, before returning the mapping back and resuming at the next instruction. 

#### Multi-Core Considerations

We have intentionally not discussed the affect of multiple processors on tracing, as to simplify earlier discussions which are
considerably complicated due to the introduction of multiple cores, the effects of which are felt strongly when working on shared resources,
in our case: _EPTs_ and _guest code_. Registers and processor-specific states (like _VMCS_ settings) are of no interest because they are not shared resources.
Traces themselves can also be considered a "shared resource", when their installation is meant to affect all cores.

Let us consider _watchpoints_. When installed on all cores with a single shared _EPT_ from a single core, we find ourselves with a few difficulties
- Editing the permissions of an _EPT_ entry, we must consider
  - That another core's MMU may be reading the entry as we are changing it. If the operation is not atomic, the read may yield corrupted data.
  - That cores which have already translated through the entry have the old permissions cached in their _TLB_, requiring we flush it which can only be done on the core itself with _invept/invvpid_.
  - That another core may wish to install a trace which may conflict with this trace (touching the same entries).
- If a large or huge entry needs to split to a smaller-sized page, we mist consider
  - That another core's MMU may be accessing the same entry as touched by the split. If the operation is not atomic, the access will yield corrupted data.
  - That cores which have already translated through the entry have the old mapping cached in their _TLB_, requiring we flush it which can only be done on the core itself with _invept/invvpid_.
  - That another core may be editing the split entry in some way, either overriding the split as it is being made or being overriden itself.
- When continuing after a trace, any _EPT_ modifications will affect all cores, removing the traces from them as well.

Let us consider _hooks_, which encounters similar situations when it comes to the _EPT_ (which we won't repeat) but also shows issues with relation to "modifying" the guest code
- An installation of an _hook_, which modifies guest instructions can collide with either guest code reading, writing or executing that instruction from another core.
- An installation of an _hook_, which requires modification of _EPT_ mapping for _Transparent Hook_ may collide with both attempted accesses to the same entry by the guest, and possible other usages in the host for the entry.

This exposes the _EPT_ as a resource that must be carefully controlled and monitored. However, one cannot "lock it" from guest access easily (so as to modify without synchronization problems), 
as it is done by the hardware, and even if it were easily possible (one could lock all cores in host) doing so would starve the guest from execution time, possibly affecting functionality of time-sensitive operations. 
Although this can be acceptable for rare occasions of limited time, it shouldn't be done for every _EPT_ modifications. Instead, several other approaches could be taken
- If not too frequent, locks can be used to prevent write collisions from host. This is not very efficent though potentially starving some cores.
- Installing multiple _hooks_ or traces on the same page can be unsupported to simplify operations and remove at least some collisions, allowing non-split and non-creation changes to the _EPT_ with some ease.
- Some modifications to the _EPT_ may be done atomically, which helps eliminate synchronization problem for editing while an entry is being accessed. Both because entries are of 8 bytes and aligned, a qword store is atomic in long mode. This has some caveats
  - Old translations in the TLB will still remain, and cores with cached translations will continue using the address, permissions and such of the old entry. 
  - When using Access/Dirty, cores with cached translation will edit the new entry even when using old translations
  - When trying to change the _memory type_, because of old cached translations, two memory types will be used by cores with and without cached translation.
  - If there are more then one possible writer, the lock prefix and exchange instructions should be used
- Flushing the TLB is not optional if the modifications must take effect on other cores. Nor is non-flushing a gurantee it will not take affect on other cores. The difficulty of flushing is that it must be done by each core itself.
  - It is possible to knowingly delay flushing as long as the old entry can still be used (its pointed address, permissions and such). Perhaps applying lazily on the next _vmexit_ instead of forcing it.
  - For flushing immediately, a mechanism for executing the flush on other cored id required. Typical implementations would use a form of _IPI_ to alert other cores. Though in the case of an hypervisor, _IPI_ is somewhat more complicated (differentiating interrupts between host and guest, forcing an exit, etc).
  - Thus an approach of write-invalidate all, gurantees the old mappings will no longer be valid (only after the invalidation is complete).

Some modifications are wanted to be core specific. Either because the trace is meant to be core specific or in the case of temporary modifications for resuming after the trace.
In such a case, with a shared _EPT_ this is not possible. In that case a per-core _EPT_ is optimal but presents some difficulties as well
- Having an _EPT_ per core requires a lot of memory, especially as the number of cores increases. Using _large_ and _huge_ pages help alleviate it, but doesn't eliminate it.
- Although allowing per core modifications, any changes that must be applied to all cores would require substantially more work (in cpu time).
- It is possible to require each cpu to make its own modifications as part of the synchronization instead of just invalidation.

A middle ground, which we espouse, is a dynamically splitting _EPT_: Starting with one shared tree of entries, and splitting per-core on demand while keeping use 
of shared entries where possible in per-core trees. With this "multi-core EPT" design we address the mentioned problems with core specific modifications, while minimizing memory consumption
only to cores that perform these and only to part of the _EPT_ entries (those that are different from the shared tree).

A form of synchronization will still be necessary for shared-modification invalidation at the least. Using an IPI is an obvious solution, but needs some careful handling:
- It must cause an exit when core is in _guest_. This can be acheived with exit controls in the _VMCS_. The _exception bitmap_, _nmi-exiting control_ and _external-interrupt-exiting_ all can be used depending on the type of _IPI_ - causing an exit first where the _VMM_ can choose whether to inject to the guest or withold. 
- It must be caught when core is in _host_. Editing the host _IDT_ to catch the specific vector is quite simple to do.
- Diffentiating between a genuine interrupt, a guest used _IPI_, and the one used for the hypervisor _IPI_ can be quite difficult. Using uncommon vectors (especially user vectors) helps eliminate this. Though one must be careful of collisions with _guest_ used vectors.
- When using a maskable interrupt, it may be masked out by the guest or host. If using external interrupts with _external-interrupt-exiting_, the guest cannot mask it out with _cli_, but it won't be delivered if the core is currently handling another interrupt.
- Interrupts are delivered by priority. Selecting a higher priority vector (if available) can allow handling while another, lower priority vector, is being handled.
- Using _NMI_ as the _IPI_ is possible, can't be masked out, and is going to be delivered over other handled interrupts (except another _NMI_). Though recognizing a genuine _NMI_ from one sent by the hypervisor can be tricky. One should also be careful with sending many _NMIs_, as genuine _NMIs_ may be lost.
- It is possible to either wait for the delivery from the initiating core or not. If only invalidation is left for the other cores, there may not be any reason to wait. One should consider if everything is in place for the initiating core to continue while the other cored are synchronizing. One example is the release of entries which should no longer be used when the new mapping takes effect. The entries can only be released after invalidation, and thus require waiting.
- Overuse of _IPIs_ for synchronization can lead to starvation of the guest.
- When waiting is not needed, using a lazy flush is definitely an option. Both sending _IPI_ but also flusing on the next _vmexit_ if the vector is blocked at the moment. One could use only lazy on exit, but there is no gurantee for when the next exit occurs.
- If interrupts delivery is virtualized, behavior can differ. Generally, however, interrupts may be blocked due to another being handled.

#### Guest Virtual Mapping

The _EPT_ translates _Guest Physical Mapping_ to _Host Physical Mapping_. Meaning that any trace placed on the _EPT_ is
placed on the _GPA_. This can still be useful as is, but in reality tracing by _Guest Virtual Addresses_ is more useful (mostly because the guest uses virtual addresses within itself).

The difference between the two is due to the guest being able to modify its virtual to physical mappings. Were they constant,
a single translation with the guest page table could yield a constant _GPA_ that could be used. Some OS do keep the same mappings 
for specific regions of the code by _locking_ them (like _NonPaged pools_ in _Windows_), especially done for drivers and _MMIO_.
But most code, and especially user mode code, can and will be paged out and moved around during standard execution. Placing traces on a _non locked_
_GPA_ would lead to it affecting other code or data when mappings are swapped - very undesirable.

To overcome this, it is necessary to create a mechanism for tracing changes to the guest page table. Such changes can come in two forms
- A write to _CR3_ replaces the entire page table, and hence mappings.
- Modifications to page table entires change the mapped physical page.

Because a _Guest Virtual Address_ is tied to a specific process (since virtual addresses can be reused in different processes), a _CR3_ change means that tracked virtual addresses may no longer point to the pages of interest. 
Tieing traces to specific address spaces (via the _CR3_ as an identifier) is required. Trapping _CR3_ should then be used to perform this switch and remote traces that do not belong to it. One should remember that each processor contains its own
_CR3_, meaning that traces should be scoped by cpu and not necessarily shared. More specifically, it is the EPT settings that control the trace that must take account of this.

Modifications of mappings in a page table can actually be tracked with the use of _write watchpoints_ on the paging entries. Because page tables use physical addresses, it simplifies tracing. 
It is possible to either track all the entries in tha page table, however this can be costly. Instead, tracking only the entries which have traces (specifically, the leaf entries) can make the task simpler. 
This, of course, assumes that only the lead entries will be modified - which is possible but not guaranteed. Tracking the entire branch will cover things like page consolidation or entire replacement. 
One caveat is the behavior access/dirty flags by the guest, which would perform _write_ to the entries for any access to the memory mapped by them, leading to the _watchpoint_ receiving false-positives and degrading performance significantly. 
If supported, using _EPT paging-write control_ can help filter these out.

### Nesting Considerations 

## Tracer Design

**use flow diagrams and discuss a recommended option for a tracer design based on the earlier section**

## Further Reading

- A similar technique to _Transparent Hooks_ is described (called _Invisible Breakpoints_) in [_SPIDER: stealthy binary program instrumentation and debugging via hardware virtualization_](https://dl.acm.org/doi/10.1145/2523649.2523675). An excellent use-case, and fascinating read.