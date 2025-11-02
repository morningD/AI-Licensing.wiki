### Readings

[CERN Open Hardware Licence](https://cern-ohl.web.cern.ch/)

[Licensing the Web](https://home.cern/science/computing/birth-web/licensing-web)

[CERN updates its Open Hardware Licence](https://home.cern/news/news/knowledge-sharing/cern-updates-its-open-hardware-licence)


### Author
[CERN](https://home.cern/)

Myriam Ayass

Andrew Katz

### Date
Mar 2020
Jan 2021 (OSI-approved)


### Features (Gen by AI)

CERN-OHL v2 explicitly covers both:

* Source (Design Documentation): schematic files, PCB layouts, HDL, CAD, or any documentation needed to make or modify the hardware.
* Products: physical items made or manufactured from that documentation.

CERN-OHL v2 explicitly includes a patent license: 

Contributors grant users permission to make, use, and distribute Products covered by their patents, to the extent necessary to exercise the licensed rights.
It also clarifies that trademarks are not licensed — users cannot imply endorsement by the original author.

Variants: 

* P (Permissive)
* W (Weak copyleft)
* S (Strong copyleft)


| Variant        | Full name             | Type            | Analogy (software) | Description                                                                                            |
| -------------- | --------------------- | --------------- | ------------------ | ------------------------------------------------------------------------------------------------------ |
| **CERN-OHL-P** | *Permissive*          | Permissive      | MIT / Apache 2.0   | Anyone can modify, redistribute, and relicense; no obligation to open derivatives.                     |
| **CERN-OHL-W** | *Weakly Reciprocal*   | Weak copyleft   | LGPL               | Must share back modifications to the licensed parts, but other parts of the product (i.e., **Available Components or External Material**) can remain closed. |
| **CERN-OHL-S** | *Strongly Reciprocal* | Strong copyleft | GPL                | Any product or design incorporating OHL-S material (excluding **Available Components**) must have its full source released under OHL-S.     |

```
  1.7 'Available Component' means any part, sub-assembly, library or
      code which:

       a) is licensed to You as Complete Source under a Compatible
          Licence; or

       b) is available, at the time a Product or the Source containing
          it is first Conveyed, to You and any other prospective
          licensees

            i) as a physical part with sufficient rights and
               information (including any configuration and
               programming files and information about its
               characteristics and interfaces) to enable it either to
               be Made itself, or to be sourced and used to Make the
               Product; or
           ii) as part of the normal distribution of a tool used to
               design or Make the Product.

  1.8 'External Material' means anything (including Source) which:

       a) is only combined with Covered Source in such a way that it
          interfaces with the Covered Source using a documented
          interface which is described in the Covered Source; and

       b) is not a derivative of or contains Covered Source, or, if it
          is, it is solely to the extent necessary to facilitate such
          interfacing.
```

| Definitions             | Meaning                            | Example                                  |
| ----------------------- | ---------------------------------- | ---------------------------------------- |
| **Source**              | Editable design documentation      | KiCad schematics, PCB layouts, CAD files |
| **Product**             | Physical hardware made from Source | Assembled OpenBot Controller board       |
| **Modified Work**       | Derivative of the Source           | Version with added Bluetooth module      |
| **Available Component** | Off-the-shelf part used in Product | STM32 chip, Wi-Fi module                 |
| **External Material**   | Separate, unrelated resource       | KiCad software, user manuals, website    |
