# AI Known Limitations

On CPU-only i5-1145G7 hardware, open-ended multi-tool `qwen2.5:3b` synthesis takes 11–43 seconds; complex queries hitting the 45s synthesis ceiling fall back cleanly to the verified deterministic planner.
