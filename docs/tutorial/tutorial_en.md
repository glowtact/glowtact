# GlowTact Tactile Sensor Fabrication Tutorial

## Parts

<img src="images/exploded_view.png" width="720">

| Part | Notes |
|---|---|
| Nitrile Membrane | Cut from a black nitrile glove |
| Textured Silicone | XP-565 clear silicone (Silicones Inc.), base to activator 10:1 by weight, about 4 mm thick, texture from P2500 sandpaper |
| Gel Holder | 3D printed. Doubles as the mold wall during casting, screwed to the mold base plate with M2 screws |
| Strip LED | With one red and one blue wire |
| Acrylic | Clear; 25.4 mm square, 6.35 mm thick. Bonded to the silicone with a 1:3 mix of Sil-Poxy and NOVOCS |
| Shell | 3D printed |
| Camera Holder | 3D printed |
| Camera | Fisheye module |
| M2 Screws | |

## Consumables and Tools

| Use | Items |
|---|---|
| Mold | 3D-printed mold base plate, P2500 aluminum oxide sandpaper, glue for the sandpaper, screwdriver |
| Cure-inhibition barrier | Inhibit X (Smooth-On), cotton swabs |
| Weighing and mixing | Digital scale, disposable cups, stir sticks |
| Degassing | Vibration table, vacuum chamber, vacuum pump |
| Bonding | Sil-Poxy (Smooth-On), NOVOCS silicone solvent, cyanoacrylate glue, toothpicks |
| Curing | Food dehydrator |
| Finishing | Steel ruler, utility knife, scissors, flush cutters |
| Electronics | Soldering iron, solder, red and blue wires |
| Testing | DC power supply, computer |

## Steps

### 1. Assemble the mold

1. Cut a square of P2500 sandpaper larger than the gel holder cavity.
2. Glue it abrasive side up onto the mold base plate. Press it flat; no lifted edges.
3. Align the gel holder on the base plate and tighten the four M2 screws.

<img src="images/01c_mold_done.jpg" width="480">

Note: the abrasive side of the sandpaper becomes the textured face of the gel. Keep it free of dust and creases.

### 2. Apply Inhibit X

1. Work in a fume hood. Pour out a small amount of Inhibit X.
2. Apply a thin coat to the sandpaper with a cotton swab, covering the whole surface.
3. Let it dry for about 20 seconds, then apply a second coat.

<img src="images/02a_swab.jpg" width="480">

Note: keep both coats thin. Sandpaper and some 3D-printing materials inhibit the cure of platinum silicone; any missed spot stays tacky after demolding.

Safety: Inhibit X is a highly flammable liquid and vapor. Work in the fume hood throughout, wear nitrile gloves and eye protection, keep it away from flames, heat and static discharge, close the bottle as soon as you are done, wash skin contact with soap and water, and leave used swabs in the waste bin inside the hood.

### 3. Weigh and mix the silicone

1. Place an empty cup on the scale and tare.
2. Pour in the XP-565 base.
3. Add the activator at 10:1 by weight. The amount is small, so pour it slowly along a stir stick for control.
4. Stir thoroughly until uniform.

<img src="images/03c_stir.jpg" width="480">

### 4. Degas

1. The stirred silicone contains bubbles. First set the cup on the vibration table for a moment so the large bubbles rise out.
2. Then place the cup in the vacuum chamber, close the lid, and run the pump.
3. Switch off the pump, vent, open the lid, and take the cup out.
4. Let it stand for 15 minutes and check that the bubbles in the cup have fully disappeared.

<img src="images/04a_vibration_table.jpg" width="480"> <img src="images/04d_take_out.jpg" width="480">

Note: bubbles left on the textured face become defects, so there must be no bubbles at all.

### 5. Pour the silicone

1. Pour the silicone slowly into the center of the mold along a stir stick.
2. Let it level itself and cover the whole sandpaper surface, about 4 mm thick.
3. Check for newly introduced bubbles.

<img src="images/05a_pour.jpg" width="480">

### 6. Bond the acrylic plate

1. Weigh Sil-Poxy (Smooth-On silicone adhesive) and NOVOCS silicone solvent at 1:3 by weight and mix well.
2. Take the clear acrylic plate and spread a thin layer over its face.
3. Lay the plate onto the silicone in the mold. It cures together with the gel and becomes the gel's rigid backing and light guide.

<img src="images/06c_place_plate.jpg" width="480">

Safety: NOVOCS is a highly flammable liquid and vapor and evaporates quickly; it is very toxic to aquatic life with long-lasting effects. Wear nitrile gloves and eye protection, keep it away from flames, heat and static discharge, and close the bottle as soon as you are done. Treat leftover mix and solvent-soaked cups and stir sticks as hazardous waste.

### Curing

Leave at room temperature for 4 hours, then post-cure at 50 °C for 2 hours in a food dehydrator to complete crosslinking and remove surface tackiness.

### 7. Demold and trim

1. Run a utility knife along the inner edge of the gel holder against a steel ruler to separate the gel from the walls.
2. Remove the screws and take off the base plate.
3. Lift the gel together with the acrylic plate out of the gel holder.
4. Trim any excess flash around the edge of the gel with the utility knife.

<img src="images/07b_unscrew.jpg" width="480">

### 8. Stretch the black membrane

1. Cut a piece of membrane from a black nitrile glove, slightly larger than the gel holder.
2. Lay it flat over the front of the gel holder and stretch it evenly.
3. Dip a toothpick in cyanoacrylate glue and apply it along the inner lip of the holder, stretching and bonding one side at a time until all four sides are fixed.
4. Let the glue set, then trim the excess membrane with flush cutters.
5. Check that the membrane is flat and wrinkle-free and that, unloaded, it touches only the peaks of the gel texture.

<img src="images/08d_done.jpg" width="480">

### 9. Wire the LED strip

1. Prepare a length of yellow LED strip and one red and one blue wire.
2. Solder the red and blue wires to the positive and negative pads of the strip.
3. Feed the wires through the hole in the shell and seat the strip inside the shell, around the outside of the acrylic plate, so that light enters the acrylic from the side.

<img src="images/09b_into_housing.jpg" width="480">

### 10. Mount the camera module

1. Seat the fisheye camera module in the camera holder, aligned with the center hole.
2. Route the flex cable out of the back of the camera holder and clip the module in place.

<img src="images/10b_done.jpg" width="480">

### 11. Final assembly

1. Fit the gel holder, with the gel, acrylic plate and membrane in it, onto the front of the shell so that the acrylic plate sits inside the frame formed by the LED strip.
2. Place the camera holder, with the camera mounted, against the back of the shell and tighten it with the M2 screws.
3. Check that the camera is centered on the acrylic plate and that no wires are pinched.

### 12. Power up and test

1. Connect the LED wires to a DC power supply and the camera to a computer.
2. Power the LEDs. The image should be a uniform light gray.
3. Press a coin onto the membrane. The contact region darkens, and the coin's edge and raised lettering are visible in the image.

<img src="images/11_coin_image.jpg" width="480">

Note: if the image is out of focus, adjust the distance between the contact surface and the camera to suit the focus distance of your camera model by making the shell taller.
