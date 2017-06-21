struct IDStack is main id generator for object's stacks. It is complex and problematic part of code little. My main demand is that the engine will often create and destruct objects in stacks and it is need to fill gaps with new objects after destroyed objects in stacks.

It include struct StackOfMark which is block of repository of ID where are put ID after destroyed objects. Repository can change its size. It reduce its size when last marks have zero ID inside.

There is counter which create new id when element of StackOfMark has zero id inside.

to call GetElement() take new id from StackOfMark block depository or from counter when depository is empty.

**Know Issues:**

* to call DeleteAllIDElements() do crash in StackOfMark because there is problem with "0xcdcdcdcd" address.

* resizing feature of blocks of StackOfMark work bad, code is complex and I solve else priorities of my project

* And I am not sure if StackOfMark is good name for the struct.

* GetElement() -> I am not sure if TakeElement is better name for it.