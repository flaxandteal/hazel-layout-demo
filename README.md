# Hazel layout demo: Knockmany control centre

An interactive design prototype of the map interface for the Knockmany Tomb monitoring site. It's a throwaway for trying out the layout, not production code.

- Real MapLibre satellite map. Collapsible results panel, a right panel opened by buttons, and a tool dock with one Map/3D control.
- 3D view: a stand-in point cloud built in code, with Go inside / Go outside.
- All readings, alerts and relations are sample data.

Two static files: `index.html`, and `tiles.json`, which holds the map tiles packed into one file. Serve them from any static host, such as GitHub Pages. Opening the file straight from disk won't work, because the page has to fetch `tiles.json`.

The component architecture draft is in `architecture.html`.

Imagery © Esri, Maxar. Check the licence before any public or production use.
