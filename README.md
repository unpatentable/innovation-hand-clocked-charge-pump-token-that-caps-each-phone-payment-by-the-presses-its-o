# Hand-Clocked Charge Pump Token That Caps Each Phone Payment by the Presses Its Owner Makes

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Digital & Information Technologies](https://unpatentable.org/innovation/?domain=digital-information-technologies)
**Subdomain:** [Malware Countermeasures](https://unpatentable.org/innovation/?domain=digital-information-technologies&subdomain=malware-countermeasures)

---

### Why We Invented This Technology
People who bank on Android phones are being robbed by malware that gains one accessibility permission, then lets a remote criminal operate their real bank app from their own phone, so the bank sees the right device and login. UK Finance's 2025 total for all mobile banking fraud is reported as £43.9m across 25,180 cases, about £1,700 each, with no split showing how much was malware ([secondary briefing, not checked against UK Finance](https://www.pk-sharma.com/briefing/android-17-accessibility-lock-only-if-advanced-protection-is-on)). One family, Mirax, is reported to have infected thousands of phones across the Middle East, Türkiye and Africa in March to September 2026, with losses in the millions of US dollars ([Cryptika](https://www.cryptika.com/new-mirax-android-malware-uses-accessibility-services-to-remotely-control-phones-and-steal-bank-funds/)), while Kaspersky reportedly counted 162,275 mobile banking malware installs, not victims, in Q1 2026 ([Newsy Today](https://www.newsy-today.com/new-android-malware-steals-data-from-banking-apps/)). The global victim count is unknown, but the harm is already happening: if nothing changes, households keep losing savings, and criminals can keep renting ready-made live-control kits such as Albiriox ([Malwarebytes](https://www.malwarebytes.com/blog/news/2025/12/new-android-malware-lets-criminals-control-your-phone-and-drain-your-bank-account)). It multiplies other harms because it defeats device recognition and on-phone approval together, weakens trust in mobile money, and pushes defenders towards restricting the same permission that blind and motor-impaired people need; I did not find a count of disabled users locked out. The best current defences are malware scanning, Android 14+ controls that let developers hide sensitive views from accessibility tools not from the Play Store ([Bitsight](https://www.bitsight.com/blog/toxicpanda-android-banking-malware-2025-study)), and Android 17's reportedly opt-in accessibility lock, but these depend on detection, app adoption or users switching them on, and do not show that the person holding the phone made the payment. It is newly addressable because current phones commonly combine touch and motion sensing, hardware-backed keys and on-device machine learning, which could help tie an approval to a physical action at the handset, although reliability across cheap phones and assistive technologies still has to be proven.

### The Innovation
## Abstract
A battery-free token, estimated at $3.40, lets a person authorise a phone payment by pressing it a number of times that matches the amount. Each full press physically carries a small capacitor from the token's power rail to a storage capacitor, making the hand the only clock of a charge pump. The stored voltage climbs above every other DC voltage in the token, so neither software nor a steady radio field should be able to imitate it. The token signs the press count with the bank's challenge, and the bank refuses any payment larger than that count allows. Malware can drive the screen but cannot press the token. Interchangeable press plates serve people who use switches, breath or light touch.

## Background & Prior Work
Banks rely on PINs, biometrics, accessibility-abuse detection, card taps and FIDO security keys. Criminals already [combine remote control with a coaxed card tap](https://www.malwarebytes.com/blog/mobile/2026/08/new-android-malware-lets-criminals-use-your-bank-card-in-real-time). [WO2013034681A1](https://patents.google.com/patent/WO2013034681A1/en) describes an LCD signing card with a button; its supercapacitor bridges time outside the field. [US9898695B2](https://patents.google.com/patent/US9898695B2/en) uses field-powered press sequences as a secret. Here, pressing itself pumps the charge, and the charge sets the payment ceiling.

The best incumbent, an NFC security key, approves any amount per tap; this token should cut the money exposed in a hijacked $60 payment about 50-fold, at about one-eighth of the price.

Basis: $5,000 assumed account limit ÷ $100 cap from three presses = 50; $29 key (recalled) ÷ $3.40 (estimate) = 8.5. The exposure gain shrinks as the intended payment approaches the limit.

## Competitive Landscape & Strategic Edge
Security-key makers sell a one-bit answer: someone touched this. Card-tap schemes prove that a card was nearby. Display tokens show transaction details, but cost more and exclude many blind users. Android Protected Confirmation offered a trusted screen, but only on supported hardware. Fraud-detection vendors try to infer remote control from behaviour, which puts legitimate accessibility users under suspicion. The shared blind spot is treating consent as yes or no. This design makes consent a physical quantity, so a swapped payment is limited by what the owner meant to spend. Because it does not need to detect or block accessibility services, screen readers can keep running.

## Core Concept
**Moving capacitor.** A spring-loaded polyimide flap carries capacitor C_f (100 nF) between two pairs of fixed gold pads, with 0.6 mm total travel.
- *At rest*, C_f's top terminal touches the 3.0 V rail (V_r) and its bottom terminal touches ground, so it charges to V_r.
- *When pressed*, the flap leaves those pads before reaching the second pair. Its bottom terminal now touches the rail and its top touches storage capacitor C_s (560 nF).

The lifted capacitor pushes charge into C_s. Holding the press adds nothing, and contact bounce adds nothing, because C_f must return fully to rest to refill. Shallow tremor therefore does not count. A welded contact stops the pump, which fails safe.

**Voltage staircase.** C_s is first reset to V_r. Let u be its voltage above the rail and a = C_s/(C_s + C_f) = 0.8485. Charge conservation gives u′ = a·u + (1 − a)·V_r, so after n presses:

u_n = V_r(1 − aⁿ)

| Presses | Voltage above rail (V) | Example payment cap |
|---|---|---|
| 1 | 0.455 | $20 |
| 2 | 0.840 | $50 |
| 3 | 1.167 | $100 |
| 4 | 1.445 | $250 |
| 5 | 1.681 | $500 |
| 6 | 1.880 | $1,000 |
| 7 | 2.050 | $2,500 |
| 8 | 2.194 | $5,000 |

After eight presses C_s sits at 5.19 V, while every other DC node is limited to 3.3 V. A short to the rail reads as zero presses. The cap table is moulded on the token in raised print and braille, with the warning "More presses let more money leave."

**Reading the charge.** A PMOS transistor joins rail and storage, with its source and body on C_s and a 10 MΩ gate pull-up to C_s. It blocks reverse flow, and resets C_s through 1 kΩ when an NMOS pulls its gate low. A 12-bit converter samples C_s ten times per second through a high-side-switched 470 kΩ/470 kΩ divider, enabled for 20 µs. Sampling draws about 1.1 nC/s, causing roughly 2 mV/s of droop. The chip confirms each press by comparing the rise with the formula, starting from the latest measured voltage, so slow pressing does not lose count. Ambiguous readings round down. The smallest step is 144 mV, about 98 converter codes after division. Half-step accuracy at eight presses needs the capacitor ratio within about 7%, so both parts use the same dielectric and a factory test press stores the measured ratio.

**Two meanings.** Pad A sets the amount. Pad B, a separate identical pump with a different texture, means "I am paying someone new."

**Transaction steps.**
1. The bank creates a single-use 128-bit nonce and a hash H of payee, amount and currency. It expires after 60 s, or up to 180 s as an account accessibility setting.
2. The app passes both to the token by NFC reader mode. The token resets both stores, verifies u < 50 mV, and saves the session in non-volatile memory.
3. The owner presses. Stored charge survives brief field dropouts; on recovery, the count rounds down.
4. The token waits for 3 s without presses (adjustable to 10 s), then signs {token ID, nonce, H, n_A, n_B, counter} using ECDSA P-256, and empties both stores.
5. The bank verifies the signature and requires cap(n_A) ≥ amount. It holds the payment if n_A exceeds the required count by two or more, or if n_B disagrees with the payee's new/known status.
6. Loans use the same caps. Raising limits or replacing a token needs a branch, post or delayed process, never the phone alone.

The bank makes the decision, so the token needs no display, payment rules or knowledge of whether the phone is honest.

**Prefabricated modules.** A sealed *core* contains the chip, key, storage capacitors and antenna. A snap-in *hand plate* contains the moving capacitor. Their keyed connector carries rail, ground, stores A and B, and a plate-type resistor. Plates include:
- a standard dome (1.5–2.5 N);
- a levered light-touch plate (0.3–0.5 N);
- a breath plate, whose 15 mm diaphragm yields about 0.27 N at 1.5 kPa;
- a 3.5 mm jack plate for existing assistive switches.

A simple assistive switch cannot move a capacitor, so the jack plate uses a two-diode Dickson stage clocked by a debounced logic gate wired only to the jack. The core can read but never drive that line. Diode drops require a second table: u_n ≈ (V_r − 2V_d)(1 − aⁿ). One-switch users can enter "new payee" and amount as two separately read bursts, a weaker but usable option.

Phones without NFC use a USB core with the same plates. The NFC version is a wallet card held or clipped behind the phone only while paying.

## Physics & Logical Feasibility
Each press moves under 0.3 µC from the harvested supply, so the hand supplies timing, not energy. Contact settling takes about 10 µs at 100 Ω, far below a 20 ms press. Phone vibration of about 15 m/s² acting on a 0.3 g flap gives 4.5 mN, over 300 times below the standard dome's force.

The main electrical hazard is that 13.56 MHz pickup could itself act as a pump clock. Each 2 mm² pad across a 0.3 mm gap has only about 0.06 pF. The layout adds ferrite, a grounded guard ring and rail filtering to hold ripple below 50 mV. The acceptance test is less than 50 mV of rise in 60 s, without presses, at 7.5 A/m. The design assumes sound token firmware, a secure bank server and an owner who controls the token.

## Implementation Readiness & Key Constraints
All parts are established: flexible circuits, snap domes, NFC secure microcontrollers and ceramic capacitors. Estimated schedule:
- **Months 0–4:** bench pump, stray-field and contact-life tests.
- **Months 4–9:** integrated core, plates and open bank-server library.
- **Months 9–15:** security evaluation and trials with disabled users.
- **Months 15–24:** bank pilot and production tooling.

Estimated development cost is $6–9 million, well below the $100 million ceiling. The hardest tasks are finding an affordable secure chip with analogue inputs, maintaining coupling across different phone antennas, and sealing moving contacts against sweat and dust. If no single chip fits, a low-power microcontroller can be factory-paired with a secure element over an authenticated link. Contact life should be tested to at least 50,000 presses.

## Utility & Purpose
The token addresses on-device fraud, where a criminal operates the victim's genuine bank app. If the owner does nothing, there is no charge and no payment, even if the criminal knows the PIN and sees every screen. If the criminal swaps a payment while the owner is confirming another, the loss is limited to the tier the owner pressed. Immediate beneficiaries are older customers, blind and motor-impaired users, people with inexpensive handsets, and banks that reimburse fraud. First use should cover new payees, transfers above a small threshold, loans and limit changes, leaving routine low-value payments unchanged.

## Potential Applications & Impact
The same core could protect mobile-money transfers, benefit withdrawals, pension changes and cryptocurrency wallets. Outside payments, press count could represent other bounded authority, such as how many files an administrator may delete or how long a remote-support session may last. Researchers could use the open circuit to study consent signals that remain meaningful on a compromised computer.

The wider effect would be a move from detecting malware to limiting what it can do. Banks could stop treating accessibility services as evidence of fraud, reducing lockouts. An open plate connector would also let assistive-technology workshops make specialised inputs without touching cryptographic keys. Over time, standards could carry a signed "authorised magnitude" alongside today's user-presence bit.

## Market/Adoption Feasibility (If Applicable)
At one million units, the estimated cost is $3.40: chip $0.90, flexible circuit $0.35, passives $0.15, moving contacts $0.15, housing $0.30, assembly and testing $0.45, key loading $0.30, and distribution and contingency $0.80. Specialist plates will cost more at low volume. Banks already post cards, which provides a delivery channel. Integration needs one app library and one server-side check, with no operating-system change. The main barriers are carrying another object, replacing lost tokens and agreeing on shared cap tables. A consortium specification would let one token serve several banks, using separate keys to prevent cross-bank tracking.

## Risk & Counterarguments
The largest remaining risk is persuasion: a caller may convince someone to press eight times. The printed warning helps, but this does not stop willing payments to fraudsters. Pad B cannot verify which new payee is being paid, so a substituted account remains possible within the pressed cap. Display tokens bind the payee better for people who can read them. Critics may say a firmware counter is simpler; it is, but it lacks the independent physical evidence and retention through power loss. People with no reliable voluntary movement, and voice-control users unable to work any plate, need another protected route. Regulators may also require separate user authentication.

## Open Questions & Future Research Directions
Key questions include whether people remember the amount table under stress, how often tremor causes an extra full press, and whether fewer tiers would work better. Tests should compare fixed tables with caps chosen by each user. Engineers should measure rectified pickup across many phones and attempt deliberate field, vibration and temperature attacks. A future version could use a hand-moved variable capacitor to generate the charge as well as clock it, allowing presses before the phone is nearby. Another direction is an audible, token-generated payee check that preserves blind access without trusting the phone. Plate-connector tampering also needs independent study.

## Novelty Threshold Justification
**High Novelty**, based on a limited search of excerpts, not a legal opinion. The closest art is the button-confirmed signing card in [WO2013034681A1](https://patents.google.com/patent/WO2013034681A1/en) and the press-sequence token in [US9898695B2](https://patents.google.com/patent/US9898695B2/en). The [Beepcard family](https://patents.google.com/patent/WO2001057625A2/en) includes a charge pump for voltage doubling in a button-operated card, and [US8112066B2](https://patents.google.com/patent/US8112066B2/en) uses press count as a pairing command. None of the excerpts showed the central combination: a hand-carried capacitor as the pump's only clock, above-rail voltage as evidence of completed presses, and that signed quantity as a payment ceiling.

## References & Prior Art Checks
- Found by search: patents linked above; [Malwarebytes, 2026](https://www.malwarebytes.com/blog/mobile/2026/08/new-android-malware-lets-criminals-use-your-bank-card-in-real-time); [MyCERT advisory](https://www.mycert.org.my/portal/advisory?id=MA-1495.112026), which advises refusing card taps requested by callers or apps.
- Recalled: J. F. Dickson, IEEE Journal of Solid-State Circuits, 1976; FIDO CTAP2; ISO/IEC 14443; Android Protected Confirmation.

**Prior art searched:**
1. "patent batteryless NFC authentication token user button press stored capacitor charge user presence required to sign transaction, number of presses indicates amount". Used: WO2013034681A1, US9898695B2, US8112066B2.
2. "bank tap physical card on phone NFC to authorise transfer malware remote control Android accessibility device takeover fraud losses limits security key transaction confirmation". Used: Malwarebytes, MyCERT.
3. "hand-operated switch commutated flying capacitor charge pump voltage above supply rail proves button press count, authentication token or smart card physical presence patent, each press transfers charge packet to storage capacitor". Used: WO2001057625A2 (Beepcard). No match for the core mechanism.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/hand-clocked-charge-pump-token-that-caps-each-phone-payment-by-the-presses-its-owner-makes)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-hand-clocked-charge-pump-token-that-caps-each-phone-payment-by-the-presses-its-owner-makes)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-hand-clocked-charge-pump-token-that-caps-each-phone-payment-by-the-presses-its-owner-makes)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2027/01/Hand-Clocked-Charge-Pump-Token-That-Caps-Each-Phone-Payment-by-the-Presses-Its-Owner-Makes.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2027/01/Implementation-Guide-Hand-Clocked-Charge-Pump-Token-That-Caps-Each-Phone-Payment-by-the-Pre.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2027/01/Industry-Impact-Report-Hand-Clocked-Charge-Pump-Token-That-Caps-Each-Phone-Payment-by-the-P.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/NhaLxyVnpHtn-ALZZ3Zr33hN008hjVaBEmrNtfXAa9c)
- [View Implementation Guide on Arweave](https://arweave.net/A4z_bu2Qxhf8vEZM3lmfNtrvKnkPz0hAie3866X0uL4)

**Suggested Citation:**
> Unpatentable.org (2027). *Hand-Clocked Charge Pump Token That Caps Each Phone Payment by the Presses Its Owner Makes.* Defensive Publication Series.
> https://unpatentable.org/innovation/hand-clocked-charge-pump-token-that-caps-each-phone-payment-by-the-presses-its-owner-makes

---

```json
{
  "domain": "Digital & Information Technologies",
  "subdomain": "Malware Countermeasures",
  "published": "2027-01-01",
  "arweave_main_tx": "NhaLxyVnpHtn-ALZZ3Zr33hN008hjVaBEmrNtfXAa9c",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "A4z_bu2Qxhf8vEZM3lmfNtrvKnkPz0hAie3866X0uL4",
  "value_unlocked": "$1.2B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
