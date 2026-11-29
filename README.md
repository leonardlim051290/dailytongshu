# Daily Tong Shu

A personal daily Chinese almanac (通书) web app: lunar date, Gan-Zhi pillars, day officer, Yellow/Black Belt, clash, suitable and avoid activities, lucky hours, Flying Stars, directions to avoid, festivals, a personal day rating, a 八字 daily reading, and a floorplan feng shui check.

**Floorplan feng shui (我家平面图风水):** upload a picture or PDF of your floorplan, set which way is north (slider, the plan's north arrow, or the phone compass) and the centre, then tag the main door, bedrooms, stove, toilet and desk. The app overlays the eight directions and centre with this year's and this month's Flying Stars, Tai Sui, Year Breaker and Three Killings, and your Eight Mansions (八宅) directions from your birth date and gender, and gives notes for each room. The plan is stored only on your device.

All calculations run on the device using [lunar-javascript](https://github.com/6tail/lunar-javascript) (MIT), inlined in `index.html`. PDF floorplans are drawn on the device with [PDF.js](https://github.com/mozilla/pdf.js) 3.11.174 (Apache-2.0) in `pdfjs/`, loaded only when a PDF is chosen. Works offline after the first visit and can be added to a phone's home screen.

Hosted with GitHub Pages from the `main` branch.

Live at https://leonardlim051290.github.io/dailytongshu/
