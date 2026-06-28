# AeroFuel Sentinel
> Chain-of-custody tracking for aviation fuel quality, from tanker delivery to aircraft uplift

AeroFuel Sentinel is an early-stage prototype for fixed-base operators and airport fuel teams who need a defensible, inspectable record of every fuel quality sampling event. The concept replaces ad-hoc spreadsheets and paper logs with a structured digital trail that follows a fuel load from delivery receipt through filtration checks to tail-number uplift records.

## Features
- Log and timestamp fuel sampling events tied to specific delivery receipts and storage tanks
- Record filter-separator differential pressure readings and flag anomalous values
- Maintain chain-of-custody linkage from supplier delivery through aircraft uplift per tail number
- Auto-generate compliance report drafts aligned with ASTM D1655 and DEF STAN 91-091 structures
- Alert on DP readings that fall outside acceptable thresholds
- Produce audit trail exports formatted for FSDO inspection review

## Integrations
None yet.

## Architecture
This is a prototype codebase exploring the data model and core workflows for fuel custody tracking. The application is structured as a single-layer app with form-driven event entry and basic report generation; no external database, messaging service, or cloud infrastructure is wired up at this stage.

## Status
> 🧪 Early prototype / concept. Not production-ready.

## License
MIT