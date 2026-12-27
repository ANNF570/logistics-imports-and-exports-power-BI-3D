=====================================================================================
 LOGISTICS : IMPORTS & EXPORTS  -  3D POWER BI DASHBOARD
 Project README  (data, files, model, measures, the 3D visual, how to connect and use)
 Author: Akif Nehal        Final visual version: Logistics 3D Pro v4.2
=====================================================================================


-------------------------------------------------------------------------------------
1. WHAT THIS PROJECT IS
-------------------------------------------------------------------------------------
A Power BI dashboard for global trade / logistics data (about 1.5 million shipments,
2017 to 2026) with a custom 3D visual.

The 3D visual is a small "digital twin" of a logistics site: a seaport with ship and cranes,
trucks, a factory (you can lift the roof and see inside), a rail terminal with a train and gantry,
an airport with aircraft, delivery vans, shops, car parks, and workers. The numbers on the
scene (shipments, tonnes, on-time %, delays, freight cost, CO2) come from the real data
through Power BI, so slicers and the Year filter change what you see.

Why it is a good portfolio piece
 - Real data work: cleaning (Power Query), a star-schema model, DAX measures.
 - A custom visual built in code (TypeScript + Three.js), not a stock chart.
 - It reads from the same model as normal visuals, so everything filters together.


-------------------------------------------------------------------------------------
2. YOUR FILES  (what each one is, keep / optional)
-------------------------------------------------------------------------------------
 logistics imports and exports Dasboard.pbix   YOUR REPORT. Contains data, model, measures, page.
                                               (Make a backup copy elsewhere.)
 logistics_bigdata_merged  (folder)            Merged data files.
 shipment data year wise   (folder)            The yearly parts of the shipment data.
 DAX_Logistics3D.txt                           The measures (formulas) in one text file.
 MODEL_AND_FIELDS_GUIDE.txt                    Table by table relationships + what goes in each well.
 Logistics3D_Pro_v4.2.pbiviz                   THE 3D VISUAL (import this into Power BI).
 HOW_TO_V4.2.txt                               Short setup note for the visual.
 source_v4.2.tar                               Full source code of the visual (backup, edit later).
 Ember_Glass_Theme.json                        Optional report theme (orange/brown glass look).
 Mono_Classic_Theme.json                       Optional report theme (black / white / grey).
 Mono_Background_1920x1080.png                 Page wallpaper that goes with the Mono theme.
 HOW_TO_APPLY_THEME.txt                        How to apply a theme and wallpaper.
 README_Logistics3D.txt                        This file.

The visual is stored INSIDE the .pbix once you add it. You only need the .pbiviz file to add it to
a new report or to upgrade it.


-------------------------------------------------------------------------------------
3. THE DATA
-------------------------------------------------------------------------------------
Main fact table: FactShipments  (one row = one shipment, about 1.5 million rows)
 Columns used by the visual:
   mode_id                  -> Sea / Air / Rail (via DimMode)
   product_id               -> product category (via DimProduct)
   ship_date                -> period (via DimDate)
   trade_direction_india    -> Import / Export / Other
   weight_tonnes            -> Total Tonnes
   freight_cost_usd         -> Freight Cost
   co2_kg                   -> CO2 Tonnes (kg / 1000)
   delay_days               -> Avg Delay Days
   delivery_performance     -> "On time", "Early", late values, blank for cancelled
 Other useful columns (for normal visuals):
   booking_date, arrival_date, delivery_date, carrier_id, origin_country_code,
   destination_country_code, origin_port_id, destination_port_id, shipper_id, consignee_id,
   total_landed_cost_usd, customs_clearance_days, damage_flag, disruption_event, status

Dimension tables
 DimMode      3 rows:  M1 = Sea,  M2 = Air,  M3 = Rail
 DimProduct   products and their category (Food & Agri, Electronics, Metals, Textiles, ...)
 DimDate      one row per day 2017-2026 with year, year_month, quarter ...
 DimCarrier   carrier_id, carrier_name, mode_id, base_country_code
 DimCountry   country_code, country_name, region ...
 DimPort      port_id, port_name, port_type, city, latitude, longitude
 DimCompany   company_id, company_name, company_type, size_class
 DimEvent     events such as COVID or Red Sea (kept disconnected, used as a list)
Delay table
 FactDelays   delay_id, shipment_id, delay_category, delay_reason, delay_days,
              delay_cost_usd, responsible_party   (only delayed shipments)
Practice table
 FactShipments_messy_practice   for Power Query cleaning practice only. Not used by any visual.

IMPORTANT TRUTHS ABOUT THE DATA (say these in an interview, they show honesty)
 - The data has only THREE transport modes: Sea, Air, Rail.
 - There is NO road, truck, van or shop data. Trucks, delivery vans, shops, cars and workers
   in the 3D scene are an illustrative story. Their counts and colours are driven by your real
   sea / air / rail volumes and by your top product categories, but they are not recorded facts.
 - Direction (Import / Export / Other): "Other" means transit or third-country trade. It is
   included in totals but not shown as inbound or outbound.


-------------------------------------------------------------------------------------
4. DATA MODEL  (how the tables connect)
-------------------------------------------------------------------------------------
Shape: STAR. Every dimension connects only to FactShipments. Many (fact) to One (dimension),
single direction (dimension filters the fact).

 DimMode[mode_id]        ->  FactShipments[mode_id]                 active
 DimProduct[product_id]  ->  FactShipments[product_id]              active
 DimDate[date]           ->  FactShipments[ship_date]               active
 DimDate[date]           ->  booking_date / arrival_date / delivery_date   inactive (optional)
 DimCarrier[carrier_id]  ->  FactShipments[carrier_id]              active
 DimCountry[country_code]->  FactShipments[origin_country_code]     active
 DimCountry[country_code]->  FactShipments[destination_country_code] inactive (optional)
 DimPort[port_id]        ->  FactShipments[origin_port_id]          active
 DimPort[port_id]        ->  FactShipments[destination_port_id]     inactive (optional)
 DimCompany[company_id]  ->  FactShipments[shipper_id]              active
 DimCompany[company_id]  ->  FactShipments[consignee_id]            inactive (optional)
 FactShipments[shipment_id] <-> FactDelays[shipment_id]             one-to-one, cross filter Both
 DimEvent                    no relationship (stand-alone list)

Rules
 - Mark DimDate as the date table (right click > Mark as date table > [date]).
 - Do not use the extra "Calendar" table; two date tables confuse filters. Delete it.
 - If you get an "ambiguous path" error, remove relationships between dimension tables
   (for example DimCountry to DimPort). Keep it a clean star.


-------------------------------------------------------------------------------------
5. MEASURES  (DAX)  -  create ONE at a time: Home > New measure
-------------------------------------------------------------------------------------
 Shipments        = COUNTROWS ( FactShipments )

 Total Tonnes     = SUM ( FactShipments[weight_tonnes] )

 On-time %        = DIVIDE (
                        CALCULATE ( COUNTROWS ( FactShipments ),
                                    FactShipments[delivery_performance] IN { "On time", "Early" } ),
                        CALCULATE ( COUNTROWS ( FactShipments ),
                                    FactShipments[delivery_performance] <> BLANK () ) )
                    (format as Percentage, 1 decimal; cancelled shipments are excluded)

 Avg Delay Days   = CALCULATE ( AVERAGE ( FactShipments[delay_days] ), FactShipments[delay_days] > 0 )
                    (average of shipments that were actually late)

 Freight Cost     = SUM ( FactShipments[freight_cost_usd] )

 CO2 Tonnes       = DIVIDE ( SUM ( FactShipments[co2_kg] ), 1000 )

Optional measures for normal visuals
 Delayed Shipments % = DIVIDE ( CALCULATE ( COUNTROWS ( FactShipments ), FactShipments[delay_days] > 0 ), [Shipments] )
 Delay Events        = COUNTROWS ( FactDelays )
 Delay Cost          = SUM ( FactDelays[delay_cost_usd] )
 Avg Transit Days    = AVERAGE ( FactShipments[actual_transit_days] )
 Freight per Tonne   = DIVIDE ( [Freight Cost], [Total Tonnes] )
 Landed Cost         = SUM ( FactShipments[total_landed_cost_usd] )

Measures have a small calculator icon. If a well shows "Sum of ..." you dragged a column by mistake.


-------------------------------------------------------------------------------------
6. THE 3D VISUAL  -  WHAT IT SHOWS AND HOW IT MAPS TO DATA
-------------------------------------------------------------------------------------
 Scene part                    Driven by (your data)
 ----------------------------  ------------------------------------------------------------
 Ship, cranes, quay            Mode = Sea. Imports unload, exports load. Size/count by shipments.
 Trucks at the quay            Carry the sea cargo to and from the factory (counts scale with volume).
 Aircraft, apron, flatbeds     Mode = Air (landing, stand, pushback, take-off, cargo trucks).
 Train, gantry, platform       Mode = Rail (arrives, is worked by the gantry, departs).
 Factory                       Total activity. Click it to lift the roof and see the inside:
                               receiving, sorting into category bins, processing, packing, dispatch.
 Category bins (inside)        Product category (top categories + Other), fill = share of shipments.
 Delivery vans, shops          Illustrative. Shop signs and the Shops card use your top 4 product
                               categories (colour + value). Busier categories get more customers.
 Cars, car parks, workers      Illustrative life in the scene (dock hands, forklifts, stevedores, rail
                               marshal, airport ground crew, shop staff, customers, drivers, strollers).
 KPI cards                     Totals of the selected period (Shipments, On-time, Avg delay,
                               Freight cost, Tonnes, CO2).
 Zone cards (on 3D)            Per-zone numbers, auto-spaced so they do not overlap.
 Play bar (bottom)             One segment per Period value (year). Click to jump.
 Charts panel (optional)       Trend Import / Export / Other, mode donut, top categories, regions.

Clicking a vehicle shows its facts panel. It also tries to filter the other visuals on the page
(by mode and direction). Test this in your report. Road vehicles filter by direction only.


-------------------------------------------------------------------------------------
7. HOW TO CONNECT AND SET UP  (step by step)
-------------------------------------------------------------------------------------
 A. Prepare the data (once)
   1. Load the yearly parts and append them into ONE table named FactShipments (Power Query,
      Home > Append Queries). Load the Dim tables and FactDelays.
   2. Model view: create the relationships in section 4. Mark DimDate as date table.
   3. Create the six base measures in section 5.

 B. Add the 3D visual
   1. Visualizations pane > ... (three dots) > Import a visual from a file > choose
      Logistics3D_Pro_v4.2.pbiviz. (Same ID as older versions, so it upgrades them.)
      If a security warning appears, choose Import. The icon appears in the visuals list.
   2. Click the new icon on the page. Resize it to cover the whole report area below the header.
   3. Fill the wells (Build visual pane):
        Period (year or YYYY-MM)    DimDate > year          (plain field, NOT the date hierarchy)
        Mode (Sea / Air / Rail)     DimMode > mode_name
        Product category            DimProduct > category
        Direction (Import/Export)   FactShipments > trade_direction_india
        Region (optional)           DimCountry > the region column
        Shipments                   [Shipments]
        Tonnes                      [Total Tonnes]
        On-time % (0 to 1)          [On-time %]
        Avg delay days              [Avg Delay Days]
        Freight cost                [Freight Cost]
        CO2 tonnes                  [CO2 Tonnes]
      Expected size: about 10 years x 3 modes x ~21 categories x 3 directions, about 1,900 rows.
   4. Check: a card with [Shipments] alone should show the full total. If the 3D shows 0 or "-",
      a well is empty, a measure is missing, or the Period well still holds a date hierarchy.

 C. Page layout (the small tile that expands)
   1. Leave a gap in your page layout (top left works) for the 2D tile. Keep your own KPI cards
      and charts outside that gap.
   2. Select the 3D visual > Format visual > "Tile position (when collapsed)": set Left %, Top %,
      Width %, Height % to match the gap. Default is 0, 0, 49, 54.
   3. Collapsed: only the flat 2D plan shows, with a "3D view" button. Everything else is transparent.
      Expanded: the visual fills the whole page in 3D with its own KPIs and a "Back to dashboard" button.

 D. Layer order (important)
   Power BI draws native visuals above a visual that is behind them. If your own charts show over the
   expanded 3D when the mouse leaves it: select the 3D visual > Format tab > Bring forward > Bring to
   front (or View > Selection pane and drag it to the top).
   Trade-off: while collapsed, a front visual blocks clicks on the native charts under it (they stay
   visible). Slicers outside the visual's area still work. Alternative: keep it at the back and keep the
   mouse on the 3D while expanded, or use a bookmark that hides the native visuals plus a normal button.

 E. Optional theme
   Add the JSON from View > Themes > Browse for themes. Set the wallpaper PNG in
   Format page > Canvas background / Wallpaper. See HOW_TO_APPLY_THEME.txt.


-------------------------------------------------------------------------------------
8. HOW TO USE IT
-------------------------------------------------------------------------------------
 Collapsed tile
   - Shows the flat 2D plan. Click the tile or the "3D view" button to expand.
 Expanded 3D
   - Drag with the mouse to orbit, use the wheel to zoom.
   - Left buttons: Overview, Factory, Inside factory, Seaport, Airport, Rail, Road, Shops (camera flies there).
   - Rotate on/off (rotation is OFF by default, it never spins by itself).
   - KPIs on/off, 3D data labels on/off, Charts on/off.
   - Pause / Play, speed 1x / 2.5x / 5x, Tour (automatic camera tour).
   - Bottom bar: one segment per year, click to jump.
   - Click the factory to lift the roof and see inside. Click again / choose another zone to go back.
   - Click any vehicle for its facts.
   - "Back to dashboard" returns to the small tile.
 Filtering
   - Year / category / mode slicers on the page filter the 3D visual too (same model).


-------------------------------------------------------------------------------------
9. TROUBLESHOOTING
-------------------------------------------------------------------------------------
 3D shows 0 or "-"             Measures not created, wells empty, or Period holds a date hierarchy.
 No 3D, a message instead      The computer or browser engine has WebGL turned off. Update graphics
                               drivers; turn on hardware acceleration.
 Slow / laggy                  Weak laptop. Shadows are heavy. Shrink the visual, close other apps.
 Old version still shows       Import the new .pbiviz again (same ID upgrades). Re-check the wells.
 Charts show through the 3D    Layer order. Use Bring to front (section 7D).
 Tile is in the wrong place    Change Tile position % in the Format pane.
 Clicking a vehicle does not   Needs the visual's table rows to be selectable. Test in your report;
 filter                        tell the developer (me) what you see.
 Year slicer cuts the visual   Make sure the visual is below the header, not covering the slicer.


-------------------------------------------------------------------------------------
10. HONEST LIMITS
-------------------------------------------------------------------------------------
 - Built and tested in a browser harness and in your Power BI Desktop screenshots; not certified by
   Microsoft AppSource.
 - Road vehicles, vans, shops, cars and workers are illustrative (no such data exists).
 - Models are stylised and built from code, not imported 3D files.
 - A Power BI visual cannot resize itself or draw over other visuals; the page-sized design and
   layer order in section 7 are the way around that.
 - Publishing to the Power BI service: custom .pbiviz files work in Desktop; sharing in the service
   may depend on your organisation's rules for custom visuals.


-------------------------------------------------------------------------------------
11. TECH STACK  (for interviews and for rebuilding)
-------------------------------------------------------------------------------------
 Languages     TypeScript (logic), Less -> CSS (style), JSON (capabilities, package settings).
 3D engine     Three.js r160 on WebGL (PBR materials, shadows, procedural textures, instancing).
 Packaging     Power BI Visuals API 5.x and the "pbiviz" tool, Node.js + npm, webpack inside pbiviz.
 Checks        ESLint and the TypeScript compiler.
 Testing       Playwright with headless Chromium for screenshots.
 Data side     Excel / CSV, Power Query, DAX, Power BI Desktop.

 Rebuild from source (needs Node.js):
   1. Extract source_v4.2.tar into a folder.
   2. npm install
   3. npx pbiviz package        -> creates dist/Logistics3D_Pro...pbiviz
   (A "Format Pane required soon" message is a warning and can be ignored.)
 Folder map inside the source:
   src/visual.ts   Power BI entry: layout (tile / expanded), data parsing, selection
   src/scene.ts    3D scene, camera, zones, data to scene
   src/world.ts    ground, roads, port, airport, rail, shops, car parks
   src/chain.ts    the timetable: every vehicle and worker is a function of the 120 s cycle
   src/crew.ts     workers and forklifts (walking, carrying)
   src/models*.ts  vehicle, building and aircraft models
   src/interior.ts the factory interior
   src/hud.ts      buttons, KPI cards, zone cards, charts panel
   style/visual.less  all styling


-------------------------------------------------------------------------------------
12. VERSION HISTORY
-------------------------------------------------------------------------------------
 v1    Logistics3D           first 3D scene
 v2    Logistics3D_Chain     choreographed chain (ship > cranes > trucks > factory), Period + Play bar
 v3    Logistics3D_Pro       black/white/grey look, factory interior, click a vehicle for facts
 v3.1  2D plan when the visual is small, 3D when large
 v3.2  no auto-rotate, big KPI cards, in-visual charts, shops and vans
 v4.0  page-sized layout, Enhance/Back, KPI/Chart/label toggles, workers and forklifts,
       data-driven shops, region chart
 v4.1  smaller shops, more cars and people, clean expanded view
 v4.2  fixed 2D tile that expands to a full-page 3D view (current)


-------------------------------------------------------------------------------------
13. WHAT TO SAY IN AN INTERVIEW (short version)
-------------------------------------------------------------------------------------
 "I modelled 1.5 million shipments in a star schema in Power BI, wrote DAX measures for volume,
  on-time rate, delay, cost and CO2, and built a custom 3D visual with TypeScript and Three.js that
  turns those numbers into a live logistics site. Filters and slicers work through the same model.
  The data has only sea, air and rail, so the road and shop scenes are illustrative and I say so."

 Be ready to explain: star schema, one-to-many relationships, date table, the On-time % measure
 (why cancelled shipments are excluded), why Period must be a plain field, and the layer-order limit.


-------------------------------------------------------------------------------------
14. KEEPING THE FOLDER TIDY
-------------------------------------------------------------------------------------
 Keep: the .pbix (plus a backup copy), the data folders, DAX_Logistics3D.txt,
       MODEL_AND_FIELDS_GUIDE.txt, Logistics3D_Pro_v4.2.pbiviz, HOW_TO_V4.2.txt, source_v4.2.tar,
       the theme you use (JSON + wallpaper), and this README.
 Old versions of the visual can be deleted; the report keeps its own copy of the visual.
=====================================================================================
