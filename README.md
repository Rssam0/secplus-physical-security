# The walk to the server rack

Security+ (SY0-701) notes, day 31. Physical security controls, told as one walk from the car park to the rack, because that is the order you actually meet them in. The building, the badge system and the numbers here are made up.

## Layer 1: outside

Perimeter first. A fence marks the line, lighting removes the dark corners, bollards stop a vehicle from reaching the wall, and signage tells people where the public entrance is so that anyone somewhere else is out of place.

Two things people forget at this layer:

- Site selection is a control. A building in a flood plain or next to a fuel depot has a problem no badge reader fixes.
- The bin store is a control. Locked and shredded, because discarded paper is still a data leak, and it is the easiest one to walk out with.

## Layer 2: the lobby

A mantrap, or access vestibule, lets one person through at a time, so a badge cannot be borrowed by two people at once. Reception with a visitor log and an escort means a stranger is always attached to someone.

Tailgating is the attack this layer exists for: following someone through a door on their badge. The polite version, where you hold the door because it would be rude not to, is called piggybacking and works just as well. Turnstiles and staff who actually challenge people are the countermeasure, not the reader.

## Layer 3: the floor

Badges should be zoned. The badge that opens the office kitchen should not open the server room; that is least privilege applied to doors.

Door behaviour matters more than the lock. Fail-safe means the door unlocks when power is lost, which is what fire codes want so people can get out. Fail-secure means it stays locked, which is what the asset wants. Where people are inside, life safety wins, so you will see fail-safe on egress routes and fail-secure on the cage itself.

Cameras and motion sensors are detective controls. They record and they alert; they do not stop anyone. They are also only worth what the response behind them is worth.

## Layer 4: inside the room

Rack locks and lockable cabinets, so one tenant's kit is not reachable by another tenant's staff.

Environmental controls are physical security too:

- HVAC with temperature and humidity alarms, because a failed air conditioner kills hardware quietly.
- Water sensors under a raised floor, since the leak is always from above or below.
- Clean-agent fire suppression instead of water near live electronics, plus the ordinary sprinklers for the building.
- UPS for the short gap and a generator for the long one, tested on a schedule rather than assumed.

## Layer 5: the people

Badge deactivation on the day someone leaves, not at the end of the month. Visitor escorts. Clean desk. Shredding. Privacy filters on screens in public areas. These cost nothing and are the ones that get skipped.

## Biometrics

Something you are: fingerprint, iris, face, palm vein. The two error rates to know are false acceptance, letting the wrong person in, and false rejection, turning the right person away. Where the two curves meet is the crossover error rate, and a lower one means a better sensor. Biometrics cannot be reset if the template leaks, so they are usually paired with a badge or a PIN.

## Why the layers

Any single control fails eventually: the reader loses power, the guard is on a break, the camera points at the wrong door. Layers mean an attacker has to beat several, and each one buys time for someone to notice. It is the same reasoning as defence in depth on a network, just with doors.

## What the exam tends to ask

- Fencing, lighting, bollards: perimeter, mostly deterrent.
- Badge, biometric, mantrap: access control, preventive.
- CCTV, alarms, sensors: detection.
- Fire suppression, HVAC, UPS: environmental.
- Fail-safe or fail-secure: read the question for whether it is about people or property.

---

The building, the badge zones, the walk and the sensor numbers above are made up to show how the controls stack. The control categories and the fail-safe and fail-secure definitions are the standard ones.
