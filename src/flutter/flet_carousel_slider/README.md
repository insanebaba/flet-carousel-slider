# flet-carousel-slider

FletCarouselSlider — a lightweight Flet control wrapping the Flutter
carousel_slider package.

Flet version: 0.80.0

Short notes
- Migrated to Flet 0.80+: Python controls use dataclass-based `@control` pattern.
- Properties are sent in snake_case from Python (e.g. `initial_page`, `enlarge_factor`).
- Enums are serialized as their string values; event handlers use typed event classes.
- Added controller methods: `next_page`, `previous_page`, `jump_to_page`, `animate_to_page`, `get_current_page`, `start_auto_play`, `stop_auto_play`.

Quick example
```python
carousel = FletCarouselSlider(
	items=items,
	height=350,
	enlarge_factor=0.5,
	auto_play=True,
	on_page_changed=on_page_changed,
)
```

See `examples/flet_carousel_slider_example` for a full demo.