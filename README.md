# Trip Fuel Calculator

A simple single-file web tool built with plain HTML, CSS, and JavaScript to estimate how much fuel a trip will need and roughly how much it will cost. It is designed to be lightweight, easy to open in any browser, and helpful for quick trip planning without needing extra apps or setup.

Features
- Fuel Type: Pick between Petrol and Diesel
- Trip Inputs: Enter distance in kilometers (km) and vehicle mileage (km per liter)
- Estimated Fuel Range: Automatically shows a rough low-to-high range (±10%) to account for traffic, hills, or road conditions
- Currency & Cost Estimate: Pick a currency (`₹`, `$`, `€`, `£`) and optionally enter the fuel price per liter to see the estimated cost and cost range
- Clear Button: Quickly wipes the number inputs and result box so you can run another calculation

How to Use
1. Open `index.html` in any web browser (or this link to use it https://amanabdullamax.github.io/TRIP-FUEL-CALCULATOR-/).
2. Choose your Fuel Type (Petrol or Diesel).
3. Enter the Distance (km) and your vehicle's Mileage (km per liter).
4. Optionally select your Currency and type the Fuel Price (per liter).
5. Click Calculate to see the fuel estimate, range, and cost breakdown.
6. Click Clear to reset the inputs and results.

Input Validation
- If distance or mileage is empty, zero, or negative, the calculator stops and shows: `"Enter distance and mileage first"`.
- If you leave the fuel price empty (or set it to 0), it still calculates and displays the fuel needed and range, just without the cost section.

 How the Math Works
- Estimated Fuel (L): `distance / mileage`
- Fuel Range (L): `0.9 × fuel` (low) to `1.1 × fuel` (high)
- Estimated Cost:`fuel × price per liter`
- Cost Range:`low fuel × price per liter` to `high fuel × price per liter`

 Tech Used
- Plain HTML, CSS, and JavaScript (all in a single `index.html` file)
- No external libraries or frameworks
