# Laboratory 6 — UML Behavioural Diagrams: Order-Queue-Outpost

This lab shows how the **Order-Queue-Outpost** project from Lab 5 behaves.
Every message in the sequence diagram is a method of a class in the Lab 5 class diagram.

| Diagram | Tool | Source | PNG |
|---|---|---|---|
| Use case | draw.io | `usecase.drawio` | `usecase.png` (2160 px) |
| Sequence | Mermaid | `sequence.mmd` | `sequence.png` (3020 px) |
| State machine | Mermaid | `state.mmd` | `state.png` (2930 px) |
| Transition table | Python 3.10+ | `state_machine.py` | — |

---

## Q1–Q3. Use case diagram

![Use case diagram](usecase.png)

**Actors (outside the system boundary)**

| Actor | Kind |
|---|---|
| Customer | Role (person) |
| Courier | Role (person) |
| Payment Gateway | External system |
| SMS Gateway | External system |

Classes such as `Order`, `OrderQueue` and the database are inside the system, so they are **not** actors.

**Use cases (7):** Place order, Pay for order, Apply discount code, Track order, Cancel order, Accept delivery, Complete delivery.

**«include» and «extend»**
- `Place order` → «include» → `Pay for order`: placing an order **always** needs payment. The dashed arrow goes from the base to the included use case.
- `Apply discount code` → «extend» → `Place order`: a discount code is used only **sometimes**. The dashed arrow goes from the extension to the base.

---

## Q4. Use case description — Place order

| Field | Description |
|---|---|
| **Use case** | Place order |
| **Actors** | Customer (primary), Payment Gateway (secondary) |
| **Precondition** | The customer is logged in, and the chosen products are in stock. |
| **Main flow** | 1. The customer chooses products and quantities and places the order.<br>2. The system creates the order and adds one order line for each product.<br>3. The system calculates the order total.<br>4. The system charges the total through the Payment Gateway (includes *Pay for order*).<br>5. The system marks the order as paid and passes it to the outpost, which puts it in its queue.<br>6. The system sends the customer a confirmation message. |
| **Alternative flow** | **4a. Payment is refused**<br>4a.1 The system cancels the order.<br>4a.2 The system tells the customer that the payment was refused. The use case ends. |
| **Postcondition** | The order is paid and waiting in the outpost queue, and the customer has received a confirmation. (After 4a: the order is cancelled and nothing is charged.) |

---

## Q5–Q6. Sequence diagram — Place order

![Sequence diagram](sequence.png)

- 6 lifelines (`:Customer`, `:Order`, `:Payment`, `:Outpost`, `:OrderQueue`, `:NotificationService`), all from Lab 5. The first arrow comes from the **Customer** actor.
- Calls use solid lines with filled heads. Returns (`total`, `accepted`, `order`) use dashed lines with open heads.
- `send(...)` is **asynchronous** (solid line, open head), because the outpost does not wait for the SMS.
- **loop** `[for each item in cart]`: step 2 repeats for each product.
- **alt** `[accepted == true]` / `[accepted == false]`: the main flow (steps 5–6) or alternative flow 4a. Only one part runs.

---

## Q7. Messages checked against the Lab 5 class diagram

| Step | Message | → Class.method | In Lab 5? |
|---|---|---|---|
| 1 | placeOrder() | `Customer.placeOrder()` | ✅ |
| 2 | addLine(p, qty) | `Order.addLine(p, qty)` | ✅ |
| 3 | getTotal() | `Order.getTotal()` | ✅ |
| 4 | process() | `Payment.process()` | ✅ |
| 5 | changeStatus(PAID) | `Order.changeStatus(s)` | ✅ |
| 5 | receiveOrder(o) | `Outpost.receiveOrder(o)` | ✅ |
| 5 | enqueue(o) | `OrderQueue.enqueue(o)` | ✅ |
| 6 | send(customer, msg) | `NotificationService.send(u, msg)` | ✅ |
| 4a.1 | changeStatus(CANCELLED) | `Order.changeStatus(s)` | ✅ |

Every message is a method of the receiving class, so the Lab 5 class diagram did **not** need changes.

---

## Q8–Q9. State machine diagram — Order

![State machine diagram](state.png)

- **States (6):** Created, Paid, Assigned, On the way, Delivered, Cancelled. Each name describes a situation, not an activity.
- **End:** Delivered and Cancelled lead to the end dot.
- **Guard:** `pay [amount ≥ total]`
- **Actions:** `/ enqueue()`, `/ send()`, `/ refund()`

**Two events that are NOT allowed (no arrow in the diagram)**

| State | Event | Why |
|---|---|---|
| Created | deliver | An order that is not paid cannot be delivered. |
| Delivered | cancel | A delivered order cannot be cancelled. |

---

## Q10. state_machine.py

`OrderStatus` is an `Enum` with the 6 states. `ALLOWED` is a dict with **7 entries, one for each arrow between two states**. The arrow from the start dot is the constructor `Order()`, and the arrows to the end dot have no event.

Run it with:

```bash
python state_machine.py
```

**Output: happy path**

```text
=== Happy path ===
place          -> CREATED
pay            -> PAID   / enqueue()
assign_courier -> ASSIGNED   / send()
pick_up        -> ON_THE_WAY
deliver        -> DELIVERED   / send()
```

**Output: forbidden event**

```text
=== Forbidden event ===
place          -> CREATED
ValueError: deliver not allowed in CREATED
```

**Output: guard is false (optional part)**

```text
=== Guard is false ===
place          -> CREATED
ValueError: pay refused: guard is false in CREATED
```

---

## My explanation

```text
Why I used «include» and «extend»:
"Place order" ALWAYS needs "Pay for order": an order without payment is never
sent to the outpost. Payment is a separate goal with its own actor (Payment
Gateway), so I drew it as its own use case and joined it with «include». The
arrow goes from the base (Place order) to the included use case (Pay for order).
"Apply discount code" happens only SOMETIMES, when the customer has a code.
Place order works fine without it, so it is «extend». The arrow goes from the
extension (Apply discount code) to the base (Place order).

How a missing arrow becomes a refused event in code:
Every arrow in the state diagram is one entry (state, event) -> next state in
the ALLOWED dict. If there is no arrow for an event in a state, for example
there is no "deliver" arrow out of Created, then (CREATED, "deliver") is not a
key in ALLOWED. Order.fire() checks the key first, and when it is missing it
raises ValueError("deliver not allowed in CREATED"). The status does not change.
So the diagram and the code always agree: 7 arrows = 7 entries.
```

---

## Files

```
README.md
usecase.drawio   usecase.png
sequence.mmd     sequence.png
state.mmd        state.png
state_machine.py
```
