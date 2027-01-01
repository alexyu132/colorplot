# colorplot
Mini CoreXY pen plotter with mechanical tool changer

# Overview
This design takes the CoreXY gantry from my Encore 3D printer and repurposes it into a pen plotter. It supports up to 8 different pens via a fully mechanical (no magnets/additional electronics) tool changing mechanism.

# Parts list
- Electronics: Mellow Fly-CDYv3 (runs RepRapFirmware, built-in WiFi)
- Motors: NEMA 17
- Linear motion: 2x MGN9 200mm (Y-axis), 1x MGN9 150mm (X-axis), MGN9C carriages on all rails
- Endstops: Generic red PCB endstops (legacy MakerBot style)
- Motion: 16T 2GT pulleys, stacked F623 bearing idlers, 2GT belts
- Power: 20V USB C PD trigger board
- Pen mechanism: MG90S micro servo + return spring
- Pens: Holders currently available for BIC cristal and Sakura Pigma Micron pens

# Companion software
The companion software is available here: https://github.com/tongning/color-plotter

This provides a webpage that lets you draw and/or import SVGs and send them to the plotter.

