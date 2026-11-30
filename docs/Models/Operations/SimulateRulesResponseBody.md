# SimulateRulesResponseBody

Simulation finished


## Fields

| Field                                                                       | Type                                                                        | Required                                                                    | Description                                                                 |
| --------------------------------------------------------------------------- | --------------------------------------------------------------------------- | --------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| `actual`                                                                    | [Operations\Actual](../../Models/Operations/Actual.md)                      | :heavy_check_mark:                                                          | What the sample got from the rules the channel ran at the time.             |
| `simulated`                                                                 | [Operations\Simulated](../../Models/Operations/Simulated.md)                | :heavy_check_mark:                                                          | What the sample would get from the rules you sent.                          |
| `sampleSize`                                                                | *int*                                                                       | :heavy_check_mark:                                                          | How many of the channel's recent requests were checked. 0 when it has none. |
| `timeRange`                                                                 | [Operations\TimeRange](../../Models/Operations/TimeRange.md)                | :heavy_check_mark:                                                          | When the sampled requests were made.                                        |