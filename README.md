# # Community Flood Early Warning & Reporting System - Freetown, Sierra Leone

**Course:** PROG101 - Introduction to Programming & Computational Thinking
**Student Name:** Eureka Wilson
**Student ID:** 905006713
**GitHub Username:** eurekawilson4-source

## 1. Problem Description
Every rainy season, Freetown experiences flash floods in areas like Kroo Bay, Wellington, Lumley, and Congo Town. People lose homes, property, and sometimes lives because there is no early warning system. Flood reports reach authorities late, mostly by word of mouth.

## 2. Proposed Solution
A simple system where community members report water level and blocked drains by SMS / USSD / App. The system checks the report, calculates the risk level, and automatically sends an alert to people in that area and to the National Disaster Management Agency (NDMA).

## 3. Who Benefits
- Residents in low-lying and coastal communities
- Market women, school children, drivers
- NDMA, Freetown City Council, Community Leaders

## 4. How It Works
1. User sends flood report: Location, Water Level, Rainfall
2. System validates the report
3. System counts reports from same location in last 1 hour
4. System calculates Risk Level: LOW, MEDIUM, HIGH
5. If HIGH, send Evacuation SMS to residents + NDMA
6. If MEDIUM, send Warning to Community Leader
7. If LOW, save report for monitoring
8. Display report on Dashboard

## 5. Pseudocode
START
  INPUT location, waterLevel, rainfall
  SET reportCount = COUNT reports from location in last 1 hour

  IF waterLevel >= 100 OR reportCount >= 10 THEN
    risk = "HIGH"
    CALL sendAlert(location, "EVACUATE - Flood Danger")
    CALL notifyNDMA(location, risk)
  ELSE IF waterLevel >= 50 OR rainfall == "Heavy" THEN
    risk = "MEDIUM"
    CALL sendWarning(location, "Stay Alert - Water Rising")
  ELSE
    risk = "LOW"
    CALL saveReport(location, risk)
  ENDIF

  DISPLAY "Report Received. Risk Level: " + risk
END

## 6. Functions / Modules
- collectReport()
- calculateRisk()
- sendAlert()
- notifyNDMA()
- displayDashboard()

## 7. Sample Output
- HIGH: "EVACUATE NOW - Flood Danger in Kroo Bay. Move to Higher Ground. NDMA Notified."
- MEDIUM: "WARNING - Water Rising in Wellington. Stay Alert. Avoid Low Areas."
- LOW: "Report Received. Risk: LOW. Monitoring Continues."

## 8. SDG Alignment
This project supports:
- SDG 11 - Sustainable Cities and Communities
- SDG 13 - Climate Action
It protects lives and property from climate-related floods.

## 9. Open Source & Digital Public Good
This project is open source under the MIT Licence. Anyone can use, improve and adapt it for free. It is a Digital Public Good because it is openly licensed, solves a public problem, works on basic phones via SMS/USSD, protects privacy, and can be reused by any district in Sierra Leone and other countries.

## 10. How to Contribute
1. Fork this repository
2. Create a new branch
3. Make your improvement
4. Submit a Pull Request

## Licence
MIT Licence - Free to use for education and public good.
