# Proposal: Watch multiple window regions for brief changes and measure redraw latency

Following up on #1, we're using HyperHand to test two Windows applications we're developing. Both can look right in before-and-after screenshots while something goes wrong in between.

We'd like the guest to **sample locally and return changes, not a stream of screenshots**. In a five-second prototype test, 500 region reads produced just three changes and four distinct images. The agent would make one request to start the watch, not 50 requests per second.

## What we're trying to catch

**Virtual Bench** is a Windows simulator we use to test the firmware for an automatic transmission controller built around an STM32 microcontroller. We can simulate vehicle sensor signals and see how the controller responds on its on-screen instrument display. In one test, the engine-speed reading showed “N/A,” then the entire row went blank, then it showed “0 RPM.” Vehicle speed stayed at 1 mph. Our screenshots were a second or two apart. We caught the blank row, but couldn't tell how long it lasted or whether we missed other changes.

We'd like to watch both readings together so we can distinguish a blank engine-speed row from a blank capture. We'd also like to monitor three on-screen lights: one blinks once a second to show the controller is running, and the other two flash when it sends or receives data. Those flashes can come and go between screenshots without anyone touching the mouse or keyboard.

**Lorelay** is a visual editor for Mermaid, a text format for describing diagrams. Users can draw a flowchart by placing boxes and connecting them with arrows instead of writing the diagram code by hand. They can also select the layout in a dropdown. We'd like to compare the default behavior and the available layout choices, including ELK and Dagre, by repeating the same edit on the same diagram.

Suppose a user gives a box a longer label and clicks Apply. The box may resize, neighboring boxes may move and arrows may reroute. **How long until the first visible response? How long until the updated diagram settles?** A final screenshot can look perfect even if the canvas briefly went blank or the user waited a second for the arrows to catch up.

With a watch armed before Apply, we'd time the first change in the affected regions and the last change followed by a defined quiet period. We'd verify the expected edit appeared so an unresponsive editor couldn't score as fast. This would measure the response as seen in guest captures, including redraws, not just time inside the layout engine. It wouldn't establish the exact instant a frame reached the physical monitor.

## What the agent would receive

Think of it as a GUI logic analyzer. The guest compares each region with its last accepted state. The proposed default report includes initial and final images, a change timeline and any gaps in coverage. Each event identifies the region, the affected pixels, the time window of the change and the relevant before/after images. Unchanged samples add no new images. The prototype also returns per-sample timing for diagnostics.

For example, our test display went **A → blank → B → A** while the speed field stayed fixed. The return to A is a third event, but it reuses the first image. That's three distinct engine-speed images and one speed reference, instead of 250 images of each field.

## Proposed interface

Keep `vm_observe` unchanged for “what's on screen now?” A watch answers “what changed, where, and when?” It runs over time, can wait for a trigger, buffers history and can be cancelled. A separate tool keeps existing calls and replies unchanged. We suggest `vm_watch_region`, but `vm_observe_region` would work too.

Here's an illustrative start request. The regions are passed directly as an array:

```json
{
  "operation": "start",
  "vm": "TestVM",
  "task_id": "bench-test",
  "request_id": "tach-01",
  "observation_id": "o-example",
  "watch": {
    "space": "client",
    "rate_hz": 50,
    "duration_ms": 5000,
    "regions": [
      {"name": "tach", "role": "signal",
       "rect": {"x": 64, "y": 40, "width": 48, "height": 16},
       "detector": {"mode": "pixels", "pixel_threshold": 0, "min_pixels": 1}},
      {"name": "speed", "role": "reference",
       "rect": {"x": 144, "y": 40, "width": 32, "height": 16}}
    ]
  }
}
```

- `start` returns a `watch_id` for `status`, `stop` and paged `result` calls. Initially: 1–5 named regions in one window, 10, 20 or 50 Hz, and a five-second total limit.
- A pixel detector can ignore small color differences or require a minimum changed area. A reference must stay visible and unchanged. If it fails, stop and flag the loss of coverage.
- Omit `trigger` to start immediately. For an indicator, specify its on/off colors and tolerance, then optionally trigger on a rising or falling edge. For example, keep 500 ms of history, wait up to 3 seconds for the transmit light to turn on, then record 2 seconds more.
- The first version is passive. A later option could arm the watch before a separately authorized click.

## What we've tested

In a Windows VM, we ran the same drawing sequence with monitoring off and on. We tested three adjacent lights and, separately, two small nonadjacent fields, varying when sampling began relative to the redraws.

- **Capture and comparison:** Six five-second runs at 50 Hz completed all 1,500 scheduled sampling intervals. In each run, the 95th percentile from starting the first read to deciding what changed was under 1 ms, within a 20 ms sampling period.
- **Short flashes:** The completed light tests caught 66 of 66 transitions at 50 Hz versus 62 of 66 at 20 Hz. A separate 50 Hz attempt stopped after 232 of 250 samples because it missed two deadlines.
- **Effect on drawing:** Across those six completed runs, the largest increase in how late the test app started drawing, measured at the 95th percentile, was 0.25 ms.

These were short tests on small regions in a controlled Windows app. They don't guarantee the same rate or overhead in a busy application. We tested the MCP interface separately in memory.

Would that separation fit HyperHand's design? Are there guest-agent or protocol constraints you'd like us to account for?
