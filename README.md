# Baskı Öncesi Kontrol

PNG print preflight for ChatGPT Work and Codex.

**Publisher:** Duru Oguz  
**Support:** duru.multishop@gmail.com  
**Plugin package:** `pod-print-qc`, version 1.4.1

Inspect the actual pixels of a PNG, preserve the original, clean a separate copy and verify the saved result. Reports distinguish total partial-alpha pixels from faint detached residue candidates and inventory near-white colors without treating every pale design detail as a defect.

The workflow produces three diagnostic PNGs, JSON reports, a per-color CSV and a connected-region CSV. Analysis-only requests keep source pixels, dimensions and metadata unchanged. For suitable flat artwork, the alpha0/255 delivery profile removes partial alpha; the conservative workflow and reviewed masks protect intended effects. With no requested size, delivery defaults to300DPI and a proportional minimum5700-pixel long edge, retaining larger sources. Enlargement does not create native detail.

The bundled scripts need access to the actual PNG and packaged resources in an execution environment providing Python, Pillow and NumPy. Python does not inherently have to be installed on your own computer. Plugin installation does not itself supply execution or file access. When these are unavailable, no pixel analysis is claimed.

Single-frame PNG only;16-bit and animated PNG are rejected. Analysis is limited to40million pixels and500,000horizontal runs per component mask. Results do not certify every Podbul requirement or guarantee a physical print result.

This repository contains documentation only. It does not host an image-processing service or accept design uploads. The plugin does not process payments. Availability and usage limits of ChatGPT/Work/Codex remain subject to the host provider's terms and account capabilities.

- [Support](SUPPORT.md)
- [Privacy policy](PRIVACY.md)
- [Terms and use information](TERMS.md)

The public plugin-directory application is being prepared. This page does not claim that OpenAI has approved or publicly listed the plugin.
