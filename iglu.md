Iglu docker is based on postgres docker. It stores the json schma for MovingBlocks metric event.

[[/img/server-iglu.jpg]]

### Description

- iglu([iglu-server-0.2.0.jar](https://github.com/snowplow/iglu))
  - It stores json schemas for the telemetry event
  - If an event that snowplow enrich doesn't find in iglu, it will be consider a bad event
  - all the event for MovingBlocks will be stored in the [iglu respo](https://github.com/GabrielXia/iglu-central/tree/master/schemas/org.terasology)

### How to use
