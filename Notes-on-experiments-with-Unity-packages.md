# InputSystem
It looks promising because it allows hooking up events and provides timestamps on all input events, neither of which the legacy Input system supports.

I thought with it I could get microsecond granularity on input timestamp, but experiments show that, at least on keyboard and mouse, timestamps are still multiples of 0.016s apart, and that looks like frame granularity to me. I don't have a reason to switch to InputSystem at this moment, and I may have to bear with frame granularity for a while. Maybe if I disable VSync I can get timestamps more granular than 0.016s?

# UIElements
It looks promising because it defines UI with a flavor of XML and CSS, allowing elements across scenes to share styles, something very painful to maintain on the legacy UI system.

However as of Unity 2019.4.3f1, UIElements only supports Editor UI, not runtime in-game UI. I may look into it again when runtime support is added.