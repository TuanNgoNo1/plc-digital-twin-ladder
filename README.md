# PLC Digital Twin: Ladder Programming Lab

A Unity digital twin for learning PLC programming on a **real** Mitsubishi FX3U station. Students run the ladder program from GX Works2. The twin only listens: it mirrors the motor and scores the result. Team project at PTIT.

| Live monitoring in Unity | Setting values in GX Works2 | Automatic scoring |
| --- | --- | --- |
| ![Telemetry](docs/images/telemetry.jpg) | ![GX Works2](docs/images/gxworks2.jpg) | ![Scoring](docs/images/scoring.jpg) |

## The main problem: one serial port, two programs

GX Works2 takes COM3, so the twin lost its data whenever a student was programming. Polling over Modbus on the RS485 board returned no bytes. The working solution reverses the direction: the PLC sends short data frames by itself, and a receive-only gateway reads them on COM5.

```mermaid
flowchart LR
  S[Student] --> X[GX Works2] -->|COM3| P[FX3U PLC]
  P --> M[Driver and motor] --> E[Encoder] --> P
  P -->|RS485 frames, COM5| G[C# gateway]
  G -->|HTTP JSON| U[Unity twin: monitor and score]
```

## Measured on the real station

| Test | Target speed | Measured | Encoder |
| --- | --- | --- | --- |
| 1: one turn | 10 RPM | 9.94 RPM | +5,000 |
| 2A: 180° forward | 5 RPM | 4.97 RPM | +2,499 |
| 2B: 180° back | 5 RPM | 4.95 RPM | −2,499 |

Limits: speed within 5%, position within 5 pulses. This run scored 10 / 10.

## Project layout

| Folder | Content |
| --- | --- |
| `unity/` | C# source, Unity 6 (6000.3.11f1). Start with `Point/Bai2PointController.cs`, `PLCController_v2.cs` and `LabUrl.cs` |
| `gateway/` | Receive-only RS485 gateway in C#. Endpoints: `/health`, `/telemetry`, `/debug` |

## Build the gateway

On Windows, run `gateway/Build-Fx3uTelemetryGateway.ps1`. Set the port with `FX3U_SERIAL_PORT` (default `COM5`) and the speed with `FX3U_BAUD_RATE` (default `9600`).

## Known limits

- Scenes, 3D models and third-party assets are not included, so the Unity project does not build as is.
- The PLC program must send the data frames. That program is not included here.
