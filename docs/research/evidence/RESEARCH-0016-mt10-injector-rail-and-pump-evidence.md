# RESEARCH-0016 evidence — MT-10 injector, rail and pump references

**Document status: Draft**

**Review: Technical Review Required**

**NOT FOR FABRICATION, FUEL SYSTEM PRESSURIZATION OR ENGINE OPERATION.**

## Sources and applicability

| ID | Source and scope | Provenance and SHA-256 |
| --- | --- | --- |
| MT-FUEL-SRC-001 | Yamaha *2022 MT-10 / MT-10SP Service Manual*, `LIT-11616-35-64` / `B5Y-28197-10`, first edition January 2022. Models MT10N, MT10NC, MT10SPN and MT10SPNC. [Project copy](https://drive.google.com/file/d/19o8TvesIJI9Aehwqv6Bbz_IlxW_iHtk6/view) | `756434721-2022-Yamaha-MT10-SP-Workshop-Manual.pdf`, 29,480,121 bytes. Project cache, New Volume and Drive SHA-256 match. Transferred 2026-09-23. `79f659b800732801713e55dd2409fe67e7085332d58436c38a69efefe961ae3b` |
| MT-FUEL-SRC-002 | Project label `YAMAHA MT 10 2022-2025 (MT 10 RN781 B5Y) THROTTLE BODY ASSY.txt`. [Project copy](https://drive.google.com/file/d/1dCjShVKVxr-0gd1VepmH2QO-7m2Epn4R/view) | 59-byte acquisition label from project source transfer, 2026-09-23. Locally hashed. `c9837dad95c5277bcaa04d9513f47b17167ad35a29d393ceecad0fd41ae5d7cd` |
| MT-FUEL-SRC-003 | Yamaha parts entries and reproduction fiches for [2022 MT-10 Intake 2](https://www.lellesmc.se/sprangskisser/yamaha/yamaha-mt-10-mtn1000-2022-pastel-dark-gray-3548/intake-2-P152852), [2022 MT-10 SP BGG3 Intake 2](https://www.partzilla.com/catalog/yamaha/motorcycle/2022/mt10-mt10spncs-bgg3/intake-2), [2022 MT-10 B5Y2 fuel tank](https://www.partzilla.com/catalog/yamaha/motorcycle/2022/mt10-mt10nb-b5y2/fuel-tank), [2022 SP fuel tank](https://www.alcoagoodtimes.com/Shop-Online/View-Parts-Diagrams/yamaha/motorcycles/2022/mt10sp-mt10spncs-mt10spns/fuel-tank/9e208580-3255-40b1-88cf-d60902a248bb) and the [Yamaha injector entry](https://yamaha-motor.com/p/part-4c8-13761-00-00). | Web lookup 2026-12-28. No immutable file digest retained. |
| MT-FUEL-SRC-004 | Yamaha March 2023 first-edition Tracer 9 GT parts catalogue, MTT890D BHX2, Malaysia, fig. 27. [Project copy](https://drive.google.com/file/d/1jucVCordIVPN2DkE9_u6PjON2vVB0qHa/view) | `Yamaha-Tracer9GT-MTT890D-BHX2-2023-Reservdelskatalog--675701565.pdf`, 8,167,159 bytes, uploaded 2026-10-16. Catalogue text inspected through Drive. SHA-256 from Drive metadata. `c81607cff89a5bd9f3dc2a79c03be50865bdfd13981c372f5e64cb290b740a37` |

## Donor service references and topology

**Status: Confirmed** for the documented donor model scope (MT-FUEL-SRC-001).

| Printed page | Donor evidence |
| --- | --- |
| 7-16 (PDF 411), also 2-6 | Fuel-line pressure at idle **300–390 kPa**. This is a donor service check at the documented operating condition. |
| 8-49 (PDF 470), also 2-5 | Fuel injector resistance **12.0 Ω**. This is a donor service specification. |
| 7-1–7-4 | In-tank pump, pump bracket and gasket, electrical coupler, liquid feed, and distinct drain and breather. Canister routing is market-specific. |
| 7-9–7-16 | Four injector connections, two rail sections joined within the fuel assembly, injector seals and retention, and locking fuel-hose connectors at pump and rail. |
| 8-46 | Float sender at the pump, with donor references of 9.0–12.0 Ω full and 213.0–219.0 Ω empty. |
| 8-33–8-35 and 9-12–9-13 | Donor ECU, fuel-pump relay, protected supply and four injector circuits. P0201–P0204 are detailed on 9-145, 9-148, 9-151 and 9-154 respectively. |

**Status: Unverified** for internal pressure regulation. The service manual
and fiche show one external liquid feed and no external rail return or
separately listed rail regulator. Printed 7-16 directs out-of-spec pressure
diagnosis to the pump assembly. This supports a returnless external layout
and pump-side regulation as a working interpretation. Internal regulator
identity, regulation reference, bypass path, setpoint and behavior under
flow require further evidence. The idle line pressure does not define project
operating pressure, injector differential pressure or calibration.

## Catalogue identities and delivered evidence

**Status: Confirmed** for catalogue applications in MT-FUEL-SRC-003.

- Throttle-body assembly `B5Y-13750-00-00`, injector
  `4C8-13761-00-00`, rail/inlet pieces `2CR-1393A-00-00` and
  `2CR-1393B-00-00`, joint `B67-13795-00`, injector O-ring
  `5PS-14147-00-00` and joint O-ring `39P-14147-00`.
- 2022 B5Y2 tank fiche pump `B67-13907-10-00`, sender
  `B67-85752-10-00`, bracket `1WS-24491-01-00`, tank seal
  `1RC-24486-00-00` and feed assembly `B5Y-13971-00-00`.

**Status: Unverified** for the delivered components. The project label and
[COMP-0005](../../components/COMP-0005-2022-mt10-throttle-body-assembly.md)
retain seller/owner provenance. The original listing and supplier or
component markings identifying the delivered injectors and rail remain
missing. A [third-party remanufacturer](https://www.injectorplanet.com/collections/denso-fuel-injectors/products/denso-297500-1110-yamaha-4c8-13761-00-00)
cross-references Denso `297500-1110` to the Yamaha injector number.
Manufacturer confirmation and delivered injector identity remain open.
Resistance, current and impedance behavior, electrical-driver compatibility,
flow versus pressure, dead time versus voltage, spray pattern, targeting,
retention and seal condition on the delivered unit remain Unverified. The
[donor harness record](../../components/COMP-0006-mt10-b5y-main-wiring-harness.md)
preserves seller-supplied `B5Y-82590-00` and acquisition provenance. It
provides no verified delivered fuel-circuit mapping.

The manual illustrates the donor fluid connector lock. Exact delivered
connector, rail inlet dimensions, seal specification, retention and condition
remain Unverified. For the injector, pump and sender electrical couplers, the
family, housing and mate, terminals, cavity numbering and viewing orientation,
primary and secondary locks, seals or plugs, and depinning and crimp or
replacement details remain unknown for the project hardware. Use the
[connector evidence template](../../templates/connector-identification-template.md).

## Yamaha in-tank pump references

Catalogue applications are distinct from the original project shortlist,
individual used units and manufacturer markings. The historical comparison and
its missing source artifacts are recorded in the
[primary record](../RESEARCH-0016-fuel-system-and-supply.md#research-chronology-and-recovered-history).

| Lead | Model-specific evidence | Unverified comparison inputs |
| --- | --- | --- |
| B67 | `B67-13907-10-00` in the 2022 B5Y2 and SP tank fiches. [Retailer cross-reference](https://www.kfm-motorraeder.de/item/yamaha-B67139071000) lists earlier `B67-13907-00-00` and `B67-13907-01-00` as replaced numbers. | Actual candidate suffix, maker markings, dimensions, retained hardware, pump curves and current, regulation and pickup details. A service replacement listing does not establish identical internals. |
| B5U | `B5U-13907-10` in the 2023 BHX2 catalogue, fig. 27 item 13. The Malaysian [BHX1 catalogue](https://www.autodenso.com.my/editor_img/Tracer9GT-BHX-1.pdf#page=45) lists `B5U-13907-00`. Both list seal `1RC-24486-00`. | Exact historical revision and condition, maker identity, flange and pickup geometry, regulation, curves and current. A [third-party used listing](https://www.motoricambi39.it/en/articolo.asp?iid=92240) claims marking `UC-T35YU62` and 86/69 mm diameters with undefined measurement datums. These are seller claims located during this audit. |
| 1RC | `1RC-13907-00` in the [B2K2 MT-09 Yamaha catalogue](https://www.yamaha-motor.com.my/wp-content/uploads/2018/08/Parts-MT09.pdf#page=50) and [2018 B90T XSR900 Yamaha catalogue](https://www.incolmotos-yamaha.com.co/wp-content/uploads/2019/02/XSR900-B90T_2018.pdf#page=48). The [US dealer fiche for 2015 FJ-09](https://www.partzilla.com/product/yamaha/1RC-13907-00-00) lists `1RC-13907-00-00`. | Historical `1RC-13907-10` and `1RC-13907-20` leads remain separate. Verify exact application, revision, manufacturer markings, mounting and operating data. No interchangeability is established. |

The seal code `1RC-24486-00` appears in the B2K2 MT-09 and BHX2 Tracer
catalogues and in the extended-number form in the MT-10 fiche. A common
seal part number does not establish flange pattern, insertion depth,
pickup/sender geometry or XJ tank compatibility. Web-only references in the
matrix were reviewed on 2026-12-28. No immutable files were retained for
those lookups. The dimensions and prices from the original comparisons
remain unverified historical evidence.

[Fuel system research](../RESEARCH-0016-fuel-system-and-supply.md) ·
[Research index](../README.md) · [Documentation index](../../INDEX.md)
