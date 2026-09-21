Using google.generativeai package [model_name="gemini-3.6-flash"]
- Should output json of form
{
  "station_name": "Shell", 
  "fuels_detected": [
    {
      "fuel_name": "V-Power Unleaded",
      "price_per_unit": 1.459,
      "total_amount": 55.44
    },
    {
      "fuel_name": "Auto Diesel",
      "price_per_unit": 1.529,
      "total_amount": 0.00
    }
  ]
}

#Unsure if station_name will actually be possible in majority of images and if its worth removing, guess if photo is taken after the purchase elsewhere will be useful as metadata will not be accurate
- Removed total_amount
<img width="785" height="590" alt="Screenshot 2026-09-21 at 10 15 38" src="https://github.com/user-attachments/assets/41a97596-1343-4914-ab1e-099f519bceaa" />
- Box around path name for image to be analysed

