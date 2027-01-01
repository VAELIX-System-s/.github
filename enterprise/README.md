<p align="center">
  <img src="assets/banner.png" alt="Vaelix Enterprise: the Vaelix mark in Systems purple, Institute blue and Manufacturing carbon fibre on a ruler line beside pixel-art of a shipping container with a custody seal, a chip and a blue shield with a check mark" width="760">
</p>

# Vaelix

**Custody you can verify.** Vaelix is engineered in the United States. It builds
technology that keeps a verifiable record of where cargo has been and who
had it.

Devices travel with the cargo. A platform checks each record they send.
It is designed so that each party to the shipment can verify the history.
Vaelix monitors cargo custody and condition. It does not monitor people and does not collect third-party data.

<sub>Status: early development. Versions stay on `v0.0.N`. Nothing has shipped, and no research results have been published.</sub>

![The Vaelix Enterprise directory in a terminal: the three organizations, what each holds, and the standards all three have switched on, read live from GitHub](assets/console.svg)

## The problem we work on

Goods change hands many times between origin and receiver. At each hand-off
someone must accept the cargo as described, in the condition described.

Conventional trackers report an exterior map pin until coverage drops
offshore or a container is buried in a vessel stack. They cannot show
whether a door was opened, cargo shifted or the cold chain failed in
transit. Our aim is to replace status estimates with a custody record that
each party can check for itself.

## One process, three organizations

Vaelix is one enterprise with three organizations. Vaelix Institute
measures. Vaelix Manufacturing builds through a test-and-release process.
Vaelix Systems is building the platform for commercial fleets. Work is designed
to pass between them in that order, so that a device and its record can be
traced back through how they were made and tested.

```text
  MEASURE              BUILD                    OPERATE
  Vaelix Institute --> Vaelix Manufacturing --> Vaelix Systems

  Research questions   Supplier qualification   Vaelix Command
  and methods,         Material and origin      Device software
  registered before    records                  Record verification
  data is collected    Serialized identity
                       Test-and-release gate    Units designed to be
  Sensing and link     Designed to file signed  claimed into service
  performance studied  firmware and a software  by the customer
  under measured       bill of materials
  conditions           for each unit
                                                        |
                                                        v
                                            One custody record that
                                            each party can verify
```

| Stage | Organization | What passes to the next stage | Status |
| --- | --- | --- | --- |
| Measure | Vaelix Institute | A study of sensing and link behavior through steel and stacked containers, with its method registered before data is collected | In progress |
| Build | Vaelix Manufacturing | Units designed to arrive registered at the factory, with a passed release gate and a file kept for each unit | Being built |
| Operate | Vaelix Systems | A custody record in which each record is checked by the platform and can be verified by the shipper, carrier and receiver | Early development |

The purpose of holding all three in one enterprise is accountability. The
enterprise is designed so that the party operating the record also answers
for how each device is made and tested.

The platform, in early development, is built around the record. Operator
sign-in uses passkeys only, with step-up confirmation for sensitive actions.
Alerts, acknowledgements and access commands are written to an append-only,
hash-chained audit record.

## Standards

1. **The record comes first.** Every design choice is judged by whether the
   custody record stays intact and verifiable.
2. **State the true status.** Say what is done, what is in progress and what
   is designed but not yet verified. Claim nothing that has not happened.
3. **Careful public words.** Public words describe what a capability does for
   the customer and follow the Vaelix disclosure policy.
4. **Cargo, not people.** Vaelix records the custody and condition of goods.
   It does not monitor people.

Every Vaelix repository is held to these rules:

- **Change goes through a pull request.** Work reaches a default branch through a pull
  request. Default branches cannot be force-pushed or deleted.
- **Releases are fixed.** Every release carries a `v*` tag that cannot be
  moved or deleted.
- **Sign-off on web commits.** Commits made on the web carry a sign-off.
- **Private by default.** New repositories start private. Keys, tokens,
  passwords and customer data must not be kept in Git.
- **Dependencies are monitored.** Security update pull requests are raised
  automatically.

## Organizations

| Organization | Purpose |
| --- | --- |
| [**Vaelix Systems**](https://github.com/VAELIX-System-s) | Builds Vaelix Command, the custody platform, with device software and the tools that verify a record is intact and came from the device that sent it. |
| [**Vaelix Manufacturing**](https://github.com/VAELIX-Manufacturing) | The production process: supplier qualification, origin records, serialized identity and a test-and-release gate. Being built. |
| [**Vaelix Institute**](https://github.com/VAELIX-Institute) | Studies sensing, communication and control under measured conditions. Questions and methods are written down first; results appear only once published. |

Product repositories are private while the product is in early development.
Only the organization profile repositories are public.

## Engagement

Vaelix is designed for shippers, carriers, 3PLs and terminal operators who
move temperature-controlled pharmaceuticals, precision industrial equipment
and regulated, high-value freight.

| If you are | Start here |
| --- | --- |
| An operator, shipper or cargo owner | [vaelix.systems](https://vaelix.systems/), the [enterprise overview](https://enterprise.vaelix.systems/) and the [contact page](https://vaelix.systems/contact) |
| An insurer, auditor or quality reviewer | The standards above, then [contact@vaelix.systems](mailto:contact@vaelix.systems) |
| A trade partner | [contact@vaelix.systems](mailto:contact@vaelix.systems) for commercial inquiries |
| A researcher | [contact@vaelix.systems](mailto:contact@vaelix.systems), about the Institute |

## Security

Report a suspected vulnerability privately to
[contact@vaelix.systems](mailto:contact@vaelix.systems). For a public
repository, **Report a vulnerability** on its Security tab also works. Do not
open a public issue.

---

Vaelix · [vaelix.systems](https://vaelix.systems/) · [enterprise.vaelix.systems](https://enterprise.vaelix.systems/) · [contact@vaelix.systems](mailto:contact@vaelix.systems)
