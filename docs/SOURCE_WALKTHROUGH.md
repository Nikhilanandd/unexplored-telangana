# Unexplored Telangana · Source walkthrough

**To add or correct a place, edit [packages/config/src/locations.ts](../packages/config/src/locations.ts).** Find the exported `LOCATIONS` array below the commented template. Each object supplies one destination page, one map point and one API record. For an existing district and category, this is the only data file you need to change.

The README describes MDX publishing. In this checkout, neither app loads the MDX files. The files in `content/`, the template script and the notes in `old-files/` can help with drafting. Saving a draft there alone won't change the site.

## 1. Add a location from start to finish

From the repository root, install dependencies with Bun and start the web app.

```sh
bun install
bun run dev:web
```

Open [Explore](http://localhost:3000/explore). Use `bun run dev` instead if you also want the API on port 4000. The web app can show places independently of the API. Map tiles still require network access.

### Try the workflow with an existing place

1. Search for `kuntala-waterfalls` in [locations.ts](../packages/config/src/locations.ts). Notice the three keys below.
2. Open [Adilabad](http://localhost:3000/districts/adilabad), switch to Locations and choose Waterfalls. The list matches `district: 'adilabad'` and `category: 'waterfalls'`.
3. Click Kuntala Waterfalls. The router puts `slug: 'kuntala-waterfalls'` in [the detail URL](http://localhost:3000/locations/kuntala-waterfalls). The detail page finds the first matching object.
4. On Explore, select the same district and category. Zoom into any cluster and open the marker's details link. It should lead to the same URL.

### Create your own entry

Search for the name, alternate spellings and slug first. For a correction, edit the existing object in place. Preserve its slug to keep shared links working. For a new place, copy a complete object into the array before its closing bracket. Keep the comma between entries.

This example uses placeholders. Replace every placeholder, including the two numeric variables, before saving.

```ts
{
  title: 'Your place name',
  slug: 'your-place-name',
  district: 'adilabad', // choose the actual district slug
  category: 'waterfalls', // choose the actual category ID
  coordinates: { lat: LATITUDE, lng: LONGITUDE },
  bestSeason: 'Verified months or season',
  accessibility: 'Describe the approach, terrain and steps',
  description: 'Describe the place and what a visitor can see there.',
  travelTips: ['Practical tip 1', 'Practical tip 2', 'Practical tip 3'],
  nearbyAttractions: ['Place A', 'Place B', 'Place C'],
  osmLink: 'https://www.openstreetmap.org/node/REPLACE_WITH_ID',
},
```

- **Identity** — Use a unique lowercase, hyphenated slug across all districts. Two places with the same name can include the district in their slugs. The validator checks uniqueness but doesn't enforce kebab case.
- **District** — Copy a slug from [DISTRICTS](../packages/config/src/index.ts). The code compares strings. It never calculates the district from the coordinates.
- **Category** — Copy an ID from [CATEGORIES](../packages/types/src/index.ts). The IDs are `waterfalls`, `forts`, `temples`, `lakes`, `reservoirs`, `archaeological`, `eco-tourism`, `food`, `viewpoints`, `wildlife`, `camping`, `museums` and `hidden-gems`. District `knownFor` tags can differ from these IDs.
- **Map position** — Check the place on OpenStreetMap. Use decimal numbers for lat and lng, and paste the corresponding node, way or relation URL into `osmLink`. GeoJSON uses the reverse order `[lng, lat]` internally. The directions and place buttons on the detail page construct URLs from coordinates, so fixing only `osmLink` won't move the pin or change those buttons.
- **Visitor information** — Follow the file's convention of three tips and three nearby names. Nearby names are plain text. Use plain text throughout because the map popups insert content into HTML.
- **Optional fields** — `entryFee`, `openingHours`, `howToReach` and `image` are strings. `facilities` is a string array. The API can return these fields, but [Destination.tsx](../apps/web/src/pages/Destination.tsx) currently omits them. To display a fee, for example, add `{location.entryFee && <p>Entry fee: {location.entryFee}</p>}` beside the visitor information after the missing-location guard.

### Check the change

Run these in a second terminal from the repository root.

```sh
bun run validate:data
bun run typecheck
bun run lint
git diff -- packages/config/src/locations.ts
```

[The validator](../scripts/validate-data.ts) fails on duplicate slugs, missing required text, unknown districts or categories and missing or nonnumeric coordinates. An empty tips or attractions array, a coordinate outside the approximate bounding box or an unexpected OSM URL prefix produces a warning. It doesn't verify the actual place, link target or district boundary.

- [ ] The data total increased by one for an addition, or stayed the same for a correction.
- [ ] Open `/locations/your-place-name` using the real slug. Check spelling, tips and directions.
- [ ] Check the district's Locations tab, then the Explore sidebar and marker. Clear the category when switching districts if results disappear.
- [ ] Check the homepage if you changed array order or totals. The first five entries are featured and the summary text is hard-coded.
- [ ] If running the API, request `/api/locations/your-place-name` on port 4000. The unfiltered list defaults to 50 records, so a new entry may be on a later page.

## 2. Follow the code from startup to a click

This is a Bun workspace. [The root package](../package.json) dispatches commands to applications under `apps/` and shared packages under `packages/`. Both apps import the same source data independently. There is no database write, import job or admin endpoint in this flow.

```mermaid
flowchart TD
  L["locations.ts · LOCATIONS"] --> C["@ut/config · index.ts"]
  B["boundaries.ts · district polygons"] --> C
  C --> W["React pages and map components"]
  C --> A["Fastify location and district routes"]
  W --> F["District and category filters"]
  F --> M["Sidebar cards and map points"]
  M --> S["Selected location slug"]
  S --> D["Destination.tsx"]
  G["geojson/districts/*.json"] --> R["Fastify GeoJSON collection"]
```

### Web application

[main.tsx](../apps/web/src/main.tsx) loads Tailwind and MapLibre CSS, creates the TanStack Query client and router, then mounts React into `#root`. [routeTree.gen.ts](../apps/web/src/routeTree.gen.ts) explicitly declares four lazy-loaded routes. [RootLayout](../apps/web/src/layouts/RootLayout.tsx) keeps the navbar visible and renders the selected page in its outlet. The query provider is available, but the pages read the arrays directly through [Vite's workspace aliases](../apps/web/vite.config.ts).

| URL | Start here | What to look for |
| --- | --- | --- |
| `/` | [Landing.tsx](../apps/web/src/pages/Landing.tsx) | `FEATURED = LOCATIONS.slice(0, 5)`, seasonal copy and navigation buttons |
| `/explore` | [Explore.tsx](../apps/web/src/pages/Explore.tsx) | Local state for the selected district, active category and map provider |
| `/districts/$slug` | [DistrictExplorer.tsx](../apps/web/src/pages/DistrictExplorer.tsx) | District lookup, Info and Locations tabs, filtered cards and previous/next navigation in array order |
| `/locations/$slug` | [Destination.tsx](../apps/web/src/pages/Destination.tsx) | Lookup by location slug, district lookup, missing-place fallback, travel information and external map links |

**How Explore updates.** [DistrictSelector](../apps/web/src/components/DistrictSelector.tsx) supplies a district slug. [ExploreSidebar](../apps/web/src/components/ExploreSidebar.tsx) derives category choices from places in that district and filters cards by both selections. Selecting a category sends its ID back to Explore. The map receives the same selections and filters the data separately. If you add a filter, update the sidebar and each map provider together. [store.ts](../apps/web/src/store.ts) defines a Zustand store, but Explore owns these selections in React state. Returning to Explore can reset them.

| Map file | When to edit it |
| --- | --- |
| [MapView.tsx](../apps/web/src/components/MapView.tsx) | Default Explore map. `buildLocationGeoJSON` turns filtered records into points. MapLibre clusters them, fits district bounds and shows popups. Check this file for point colors, layers or cluster clicks. |
| [GoogleMapView.tsx](../apps/web/src/components/GoogleMapView.tsx) | Optional Explore provider. Draws polygons and advanced markers with info windows. The toggle appears when Vite sees `VITE_GOOGLE_MAPS_API_KEY`. For local use set it in `apps/web/.env.local` and restart Vite. Browser keys are visible to visitors. |
| [Map.tsx](../apps/web/src/components/Map.tsx) | Separate district page map. Creates individual MapLibre markers and uses district center and zoom. Changes to Explore's map won't automatically change this one. |

For styling, start with [tailwind.css](../apps/web/src/tailwind.css), [theme.ts](../apps/web/src/theme.ts) and the [shared UI exports](../packages/ui/src/index.ts). Change shared buttons, badges, inputs and cards there when the change should affect multiple pages.

### API application

[index.ts](../apps/api/src/index.ts) starts Fastify on port 4000. [app.ts](../apps/api/src/app.ts) registers CORS, Swagger, route prefixes and health reporting. Use [Swagger UI](http://localhost:4000/docs) to try requests. All listed calls use GET.

| Route | Implementation and result |
| --- | --- |
| `/api/health` | Server status and timestamp |
| `/api/locations?district=adilabad&category=waterfalls&limit=10&offset=0` | [locations.ts](../apps/api/src/routes/locations.ts) filters before slicing. `total` counts all matches before pagination. |
| `/api/locations/kuntala-waterfalls` | Returns the record plus `districtName`. An unknown slug returns 404. |
| `/api/districts` and `/api/districts/adilabad` | [districts.ts](../apps/api/src/routes/districts.ts) reads `DISTRICTS`. The list currently serializes to empty objects because its item schema declares no properties. The single-district handler looks up one slug. |
| `/api/geojson/districts` | [geojson.ts](../apps/api/src/routes/geojson.ts) reads individual JSON files from `geojson/districts/` in development. The checked-in folder has no features. The single-slug endpoint always throws a 404. |

## 3. Changes that touch several files

**New district.** Add metadata to `DISTRICTS` in [config/index.ts](../packages/config/src/index.ts), including a unique slug, center, zoom, description and tags. Add a matching feature in [boundaries.ts](../packages/config/src/boundaries.ts). Both Explore providers use the first polygon ring, so review their handling before introducing multiple rings or a MultiPolygon. Match the slug in the feature properties and location records. Check the selector, polygon click, district view and previous/next order. The API GeoJSON folder is separate.

**New category.** Extend both `Category` and `CATEGORIES` in [types](../packages/types/src/index.ts), then update the validator's `VALID_CATEGORIES` and the API location route's `categories`. Search for `CATEGORY_EMOJI` and `CATEGORY_COLORS` in all three map components and the district and destination pages. Add a place using the ID so the filter has a match.

**New field.** Change `LocationData` in the shared locations file. Use an optional field when existing records lack it. Update the rendering component and any required validation. The separate `LocationFrontmatter` interface describes MDX metadata. Editing it alone won't change the live record type.

## 4. Build and review

- `bun run check` runs type checking and linting. Data validation is separate. Husky's pre-commit hook runs lint-staged and its pre-push hook runs type checking and Vitest with a pass-with-no-tests option. This checkout contains test configuration but no tracked test suites.
- `bun run build:web` type-checks and builds Vite output in `apps/web/dist/`. A static host needs an SPA fallback to `index.html` for direct visits to nested URLs.
- `bun run build:api` runs TypeScript and bundles the Fastify entry with esbuild targeting Node 22 in `apps/api/dist/`. `bun run build` dispatches workspace builds. Rebuild and redeploy each app you serve after data changes. Updating the API alone leaves the old data inside an existing web bundle. This checkout doesn't specify an automated deployment target.

### Baseline for troubleshooting

At review time the validator passed with **84 locations and zero warnings**. All 32 configured districts have records and matching boundary slugs. Eleven of the 13 category IDs are used. The validator prints a fixed denominator of 33 districts. The landing page says 42 destinations and 33 districts, and the Explore sidebar also hard-codes 33 districts. Use the arrays for current counts. If you maintain the summary text, derive totals from `LOCATIONS.length`, `DISTRICTS.length` and `CATEGORIES.length` so future additions stay in sync.
