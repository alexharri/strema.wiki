# Goals

 - Reject data that does not strictly conform to the schema. __No conversions__.
 - Nudge users towards making schema changes backwards-compatible.
 - Have a simple schema template syntax that feels at-home in TypeScript.
 - Emit type errors for invalid templates at compile time, __not run time__.
 - Support basic validation rules to reduce boilerplate code.

# Non-Goals

 - Support complex or niche validation rules. Users are responsible for validating incoming data.
 - Enforce the presence of fields in incoming data.
 - Support validating non-JSON values such as `Map`, `Set`, `Date`.
 - Transform or convert incoming data via rules such as `uppercase` or `precision`.