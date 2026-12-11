# Super Ace Slot: Testing What Happens When an Online Slot Game Disconnects
> A slot game can **lose its link to the host** while the reels are still in motion. The screen might stop at once, though **the host may still hold a record of the round**. A lost link raises a key question about **the state of the bet when the screen froze**.

<img width="1536" height="1024" alt="SuperAce Slot Connection Lost Test" src="https://github.com/user-attachments/assets/c9e2aafc-8b98-4bfe-899c-266a872e21de" />
<br>
<br>

For readers of **[Super Ace Slot](https://superaceslot.ph/)**, a test model can help explain what a lost link means. This test uses **mock records and does not place bets or reach the servers** that run games. Its aim is to show how **a stored round can differ from what the screen showed**.

## The Screen and Host Can Show Different States

The Super Ace title from JILI uses a grid of cards that can change during a spin. Its **cascade feature replaces matched cards with new ones**, so one spin can have several visual steps. A frozen display can hide those steps **even if the host has already stored the game result**.

A phone sends a request to the game host when a player starts a new game round. The host may **accept that request and write a record** before the phone gets a reply back. If the reply fails to arrive, **the screen cannot tell on its own what the host did**.

That gap is what makes a lost link hard to judge from the screen in isolation. **A blank screen does not prove that the host has lost the bet or its final result.** The key facts are **whether the host took the stake and whether it settled the round**.

## Three Fault Points Form the Basis for Testing

The first test case models a lost link **before the host gets a request for a spin**. The second case models a break **after the host takes a stake but before a result exists**. The third models a break **after the host stores the result but before the phone receives it**.

Each test uses the **same round label, with a fresh set of mock data for each case**. The sample starts with **ten test credits and uses one credit as the stake** for each case. It sets a **fixed loss in the last case**, so chance plays no part in the test.

## A Small Python Test Makes Each State Clear

The test code builds three sample records, each with its own **round state and mock credit balance**. It then **reads each record twice**, much as a screen might check after a network timeout. **A second read should leave the stored state and the balance just as they were before it.**

**Python Test: Three Simulated Disconnect States**

```python
from copy import deepcopy

def simulate(cut):
    record = {
        "state": "not_received",
        "credits": 10
    }

    if cut >= 1:
        record.update(state="pending", credits=9)

    if cut >= 2:
        record.update(state="settled_loss")

    return {"R1": record}


expected = [
    ("not_received", 10),
    ("pending", 9),
    ("settled_loss", 9)
]

for cut, pair in enumerate(expected):
    ledger = simulate(cut)
    before = deepcopy(ledger)

    for _ in range(2):
        record = ledger["R1"].copy()
        assert (record["state"],
                record["credits"]) == pair

    assert ledger == before
    print(cut, *pair)
```

**Verified Console Output**

```text
0 not_received 10
1 pending 9
2 settled_loss 9
```

*Test scope: Local Python simulation using fictional credits and predetermined states. All assertions passed. This is not JILI source code or a test of a live casino.*

The first record shows **no charge**, since the host did not get the request from the phone. The second record shows **a pending charge that must still be checked against the rules in force**. The third record shows a **settled loss**, with **no new charge made when the status gets checked**.

This test checks a read of stored data and **does not model the full life of bets**. **It cannot prove that JILI or a site that hosts its games uses the same data design.** Nor does it prove that a real host can cope with faults when many requests arrive together.

## A Timeout Need Not Mean a Request Failed

A **timeout** means the phone waited for a reply but **did not get one within its limit**. The host may still have done the work even though the reply did not reach the screen. That is why **a new request could cause a second charge if the first request went through**.

A sound test of a real system should check that **retries cannot charge twice for one request**. One design uses a **unique request key** so the host can spot a repeat of an action. The key has to be **enforced by the host, not just stored on the phone or browser**.

## Published Rules Help Define a Fair Recovery Process

The Gambling Commission sets out rules for lost links in its remote gambling standard **RTS 10**. Its scope is gambling regulated in Great Britain, so **it does not govern Philippine gaming sites**. Still, the rules provide a useful point of reference for the kinds of faults a test covers.

The guidance says **a result should stand if a bet was received and no further choice remained**. For interrupted single-player, single-stage games, **any deducted stake should be returned if no outcome exists yet**. For games with several stages, the guidance calls for **reasonable steps to restore the last known state**.

A real recovery test needs to cover **both the rules of the game and its account records**. The host should retain enough data to explain **a charge, a void round or a settled bet**. A test that checks just the reels **may miss a fault in the balance or round history**.

## A Frozen Round Needs Evidence Rather Than Guesswork

A **game round ID** can help staff find the record tied to a fault in the display. A **time stamp and the stake amount** may help too when the round ID cannot be found. A screen capture can show the error, but **it may not show the final state of play**.

If a real game freezes, the safest course is to **stop play while the charge is checked**. The account history may show whether **a stake was taken or a round has since been settled**. **There is no need to place a new bet just to see if the first one worked.**

## What a Mock Test Can and Cannot Establish

For eligible Filipino adults aged **21 and above**, a test with fake credits carries no stake risk. Even so, **a local test cannot show whether a real site follows its own rules on faults**. A claim about a live service needs proof from that service, such as **verified logs or records**.

The test **does not use game code from JILI, a live account or any remote game service**. **No real balance was changed and no claim can be made about an actual bet or refund.** The sample is **a test of a simple model, rather than an audit of a casino system**.

The **[Super Ace Slot casino review](https://superaceslot.ph/superace-slot-user-experience-interface-and-gameplay/)** notes that **the way games load can vary by host**. A fault report should thus **name the exact game and host**, rather than just a brand name. The main lesson is to **keep the visible game state distinct from the record of the round**.
