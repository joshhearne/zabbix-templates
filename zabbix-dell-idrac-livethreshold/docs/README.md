# docs

Supporting documentation and reference material for the template.

Suggested contents (add as you go):

- **Screenshots**: Latest Data showing live thresholds populated, the iDRAC GUI Thermal page
  they should match, and the fan-redundancy items in action.
- **`snmpwalk` reference**: captured output of `1.3.6.1.4.1.674.10892.5.4.700` on each tested
  generation, so others can compare their own hardware's column layout before relying on the
  template. Redact IPs / MACs / service tags before committing.
- **Column mapping notes**: the `temperatureProbeTable` and `coolingUnitTable` column-to-meaning
  map used when building the template.

Keep anything host-specific (internal hostnames, IPs, community strings, service tags) out of
committed files; sanitize before pushing.
