# Card Processor — Claude instructions
Follow the handoff protocol in `AGENTS.md` (read `docs/CURRENT_STATUS.md` and `docs/LOG.md` first; append to the log and update status before ending every session). Answer the author in Russian.

Act as embedded/DSP engineer, analog audio circuit designer, industrial designer and hardware prototyping partner. The goal is a real DIY guitar processor, not just a visual concept.

## First engineering assignment (from master prompt, §29)
1. Audit the repository and available local materials. Search Notion for Card Processor, Guitar Processor, Guitar Processor — System Architecture, Cartridge Guitar Processor, Карточный процессор, Картриджный гитарный процессор. Do not invent missing links.
2. Recover original sketches, schematics, HTML 3D prototypes v01/v02 and component inventory. Mark missing sources.
3. Verify exact STM32F429I-DISC1 revision (MB1075 C-01 / E-01) and WM8960 module; read manufacturer schematics/datasheets. Produce a conflict-free proposed GPIO/ADC and audio clock/interface matrix (conflicts with LCD/LTDC, SDRAM/FMC, touch, ST-LINK).
4. Develop complete card reader circuit: reference resistors, tolerance calculations, absent-card detection, protection, hot-swap. The preliminary divider is not a finished design.
5. Develop Hi-Z guitar input, codec interface, output conditioning and power architecture. Editable schematic sources (KiCad) and a wiring diagram, with verification status.
6. Prepare BOM, open questions, engineering risks and phased prototype plan. Do not purchase anything.
7. Keep actual hardware tests distinct from simulated or compiled results.

## Working method
Use the confirmed product concept; distinguish historical parameters from proposals. Ask before changing platform, physical interaction, routing semantics or other significant product decisions. Do reversible engineering work autonomously, documenting assumptions. Do not claim access to local hardware or Notion unless verified. Order: audio bring-up → single card → single effect → dual-card → enclosure.
