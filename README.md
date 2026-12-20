# TRIP-FUEL-CALCULATOR-
wht it is 
A tool to estimate how much fuel a trip will need and roughly how much it will cost. Built with plain HTML, CSS, and JavaScript.

Features
- Pick Petrol or Diesel
- Type distance in km and mileage (km per liter)
- Shows a rough low-to-high range (±10%) for traffic and road conditions
- Pick a currency (`₹`, `$`, `€`, `£`) and enter price per liter to see estimated cost and cost range
- Clear button to wipe inputs and results

How the Math Works
- Estimated Fuel (L):`distance / mileage`
- Fuel Range (L):`0.9 × fuel` to `1.1 × fuel
- Estimated Cost:fuel × price per liter
- Cost Range:low fuel × price` to high fuel × price

