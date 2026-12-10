# Support — Baskı Öncesi Kontrol

**Publisher:** Duru Oguz  
**Contact:** [duru.multishop@gmail.com](mailto:duru.multishop@gmail.com)

For help, include the plugin version, selected profile, PNG dimensions and the error message. Begin with a description rather than sending the full design. Remove passwords, API keys, confidential customer details and unrelated personal information. No support response-time guarantee is specified.

## Common questions

**No execution or file access:** The plugin needs actual PNG bytes and a host-provided Python environment with Pillow and NumPy. Installation alone does not provide these capabilities. If they are absent, the assistant must state that pixel processing was not executed.

**Unsupported or oversized PNG:**16-bit and animated PNG are rejected. Images over40million pixels or masks over500,000horizontal runs exceed the analyzer's implementation limits. A resized chat preview is not the original file.

**Partial alpha remains:** The conservative profile preserves normal edge alpha and intentional translucent effects. Only the alpha0/255 profile intentionally normalizes all partial alpha, which can harden contours.

**Near-white colors:** Cream, highlights, pastels and pale artwork are not automatically defects. The report inventories them; interpretation requires the design context.

**Files and deletion:** Outputs are written in the task's execution environment. Manage host-stored files and conversations using that host's actual controls. The plugin has no publisher-operated upload account or deletion dashboard. Questions or requests concerning correspondence sent directly to the publisher can be directed to the email address above.

[Privacy policy](PRIVACY.md) · [Terms and use information](TERMS.md) · [Home](README.md)
