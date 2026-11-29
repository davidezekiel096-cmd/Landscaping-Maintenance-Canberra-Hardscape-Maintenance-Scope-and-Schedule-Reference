# Landscaping Maintenance Canberra: Hardscape Maintenance Scope and Schedule Reference

A structured reference for planning hardscape landscaping maintenance on Canberra residential, body corporate and commercial properties. Scope, frequency, pricing and constraints are taken from the published maintenance packages of [Landscapers Canberra](https://www.landscaperscanberra.com), a locally owned business that has been landscaping Canberra for the last decade.

## Contents

1. Overview
2. Scope definitions
3. Package parameters
4. Frequency selection logic
5. Asset inspection checklist
6. Failure modes and early signs
7. Seasonal schedule for Canberra
8. Budget model
9. Integration with build works
10. FAQ

---

## 1. Overview

Landscaping maintenance splits into two domains:

```
hardscape  -> built elements: paving, concrete, driveways, walls, drainage, fencing
softscape  -> living elements: plants, lawns, beds, mulch, treatments
```

Landscapers Canberra handles hardscape maintenance directly. Softscape work is referred to Gardeners Canberra, a sister business in the JPB Group, and both can be combined into one package.

---

## 2. Scope Definitions

### 2.1 Hardscape (Landscapers Canberra)

| Asset | Typical Tasks |
|---|---|
| Expansion joints | Inspect, clean, reseal |
| Paving | Replace loose or broken pavers, re-sand joints, reseal |
| Concrete | Reseal, monitor cracking |
| Driveways | Driveway repairs to pavers, bitumen and concrete |
| Pathways | Level and replace pavers |
| Retaining walls | Repair walls, replace sleepers, re-point rock walls |
| Stone re-pitching | Reset stonework |
| Pool paving and coping | Replace and reseat |
| Irrigation | Check and repair |
| Drainage and stormwater | Clear and repair drainage for walls and paving |
| Fencing | Repair or replace fences and gates, including pool and Colorbond fencing; replace panels |

### 2.2 Softscape (Gardeners Canberra)

- Plants, flowers, shrubs and trees
- Flower beds and planting
- Mowing, trimming and aerating
- Herbicide and pesticide treatments
- Mulching

---

## 3. Package Parameters

```yaml
provider: Landscapers Canberra
service: landscaping maintenance
clients: [domestic, body_corporate, commercial]
frequency_options: [weekly, fortnightly, monthly]
single_visits: available for some repairs
crew_size: 2
minimum_visit_hours: 2
extra_time: travel, waste disposal, product collection
annual_price_range_aud: [8760.00, 12760.00]
gst: included
products_included_aud_per_year: 760.00
package_cap_per_year: 20
combine_softscape: true
```

The 20-package cap exists to maintain quality control and time allocation.

---

## 4. Frequency Selection Logic

```
if property has pool coping, extensive paving and retaining walls:
    frequency = weekly or fortnightly
elif property is body corporate or commercial with high foot traffic:
    frequency = weekly
elif property is residential with a driveway, paths and some walls:
    frequency = fortnightly or monthly
else:
    frequency = monthly or single visits for repairs
```

This is a planning heuristic. The final schedule is customised to the property.

---

## 5. Asset Inspection Checklist

Run on every visit:

- [ ] Paving: loose, broken or sunken pavers
- [ ] Joints: washed-out sand, open or failed expansion joints
- [ ] Concrete driveway: new cracks, worn sealing
- [ ] New paved driveway: settlement at edges, joint loss
- [ ] Retaining walls: lean, bulging, rotting sleepers, loose rocks
- [ ] Drainage: blocked inlets, ponding behind walls or on paving
- [ ] Irrigation: broken heads, leaks, dry patches in turf
- [ ] Pool coping: loose or lifting pieces
- [ ] Fencing: loose panels, gate alignment

---

## 6. Failure Modes and Early Signs

| Failure | Early Sign | Cause | Maintenance Response |
|---|---|---|---|
| Sunken pavers | Puddles on paving | Base settlement, water ingress | Lift, rebed, relay |
| Cracked concrete | Hairline cracks | Movement, missing joints | Monitor, reseal, repair |
| Wall lean | Gaps at top course | Water pressure behind wall | Clear drainage, repair wall |
| Joint loss | Sand on surface after rain | Storm runoff | Re-sand joints |
| Rotting sleepers | Soft timber | Moisture contact | Replace sleepers |
| Dry turf patches | Brown spots in summer | Irrigation fault | Repair irrigation |

Catching these early avoids full driveway repairs or wall rebuilds.

---

## 7. Seasonal Schedule for Canberra

| Season | Focus |
|---|---|
| Spring | Post-frost check of paving, concrete and joints; irrigation start-up |
| Summer | Irrigation checks; heat-related turf stress; storm drainage checks |
| Autumn | Clear drainage before winter; check walls and fences |
| Winter | Frost movement on paving; sleeper and timber checks |

Canberra's frosty winters and hot summers put paving and concrete through repeated expansion and contraction, which is why joints feature in every season.

---

## 8. Budget Model

```
annual_cost        = 8760.00 .. 12760.00   (AUD, incl. GST)
products_included  = 760.00                (AUD per year)
monthly_equivalent = 730.00 .. 1063.33     (annual / 12)
```

The monthly equivalent is a simple division for budgeting and is not a published monthly rate.

---

## 9. Integration With Build Works

Maintenance works best when planned alongside the original build. Landscapers Canberra also provides:

- **Driveway construction:** concrete driveway (200mm excavation, 150mm slab, expansion joints), new paved driveway (300mm excavation, 80mm pavers on sand bedding), rigid paved and bitumen
- **Driveway construction Canberra rates per m²:** removal $10.00 to $40.00, preparation $10.00 to $55.00, surface $60.00 to $120.00
- **Turf Canberra:** supply and installation of turf for Canberra properties from $50.00 per m² for areas over 60m², with 100mm of old lawn and dirt removed first
- **Turf installation for Canberra conditions:** green-all-year turf needs constant watering and twice daily above 35°C; dormant-in-winter turf needs less than half the water
- **Landscape design and garden design:** landscaping plans provided if needed, or work from the client's own design
- **Fixed priced landscaping packages:** $9,000, $15,000 and $26,000 plus GST, or from $55.00 per m² plus GST for areas over 300m²

Homeowners searching new driveway Canberra, landscaping Canberra or landscapers Canberra often need both the build and the upkeep. Planning them together means expansion joints, drainage and edging are designed with maintenance in mind.

---

## 10. FAQ

**What does landscaping maintenance Canberra cover with Landscapers Canberra?**
Hardscape: joints, paving, concrete, driveways, pathways, retaining walls, stone re-pitching, pool coping, irrigation, drainage and fencing.

**What does it cost?**
$8,760.00 to $12,760.00 per year including GST, with $760.00 of repair products included.

**How many people attend each visit?**
Two, for a minimum of 2 hours.

**Is softscape included?**
Softscape is referred to Gardeners Canberra and can be combined in one package.

**Why only 20 packages per year?**
To maintain quality control and time allocation.

---

## Contact

Quotes and enquiries: [Landscapers Canberra](https://www.landscaperscanberra.com) · 0493 374 722 · Monday to Friday 7:00am to 5:30pm, Saturday 7:00am to 2:00pm.
