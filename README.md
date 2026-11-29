# CarParkingAI

Training a car to park itself with Reinforcement Learning in Unity, using the [ML-Agents](https://github.com/Unity-Technologies/ml-agents) toolkit.

![Car parking demo](demo.gif)

## Overview

An agent drives a car in a city-like scene and has to reach an empty parking spot. The project has three agent variants (`Level0`, `Level1`, `Level2`), each with its own observations and reward logic. Trained models for some of them are included in `CarParkingMLagents/Assets/TrainedModels/`.

- **Actions:** continuous. The first value is throttle, the second is steering.
- **Observations:** car speed, position relative to the scene, rotation, and (in `Level0`) the direction and position of the target spot.

## Reward design

- **Time pressure:** a small per-step penalty, so the agent learns to park quickly.
- **Success:** a positive reward when the car stops inside the target spot. The episode then ends.
- **Failure:** a negative reward on collision with walls or other cars. The episode then ends.
- **Shaping:** a small reward for moving in the direction of the target spot.

The exact values differ between the variants. See `CarParkingMLagents/Assets/Scripts/` (`CarAgent.cs` and `Level*/CarAgent2Level*.cs`).

## Requirements

- Unity **2022.3.12f1**
- ML-Agents package, included in `CarParkingMLagents/Packages/com.unity.ml-agents`

## How to run

1. Open the `CarParkingMLagents` folder in Unity Hub.
2. Open the scene `Assets/Scenes/CarParking.unity`.
3. Press **Play** to watch the agent. The trained models are in `Assets/TrainedModels/` and can be assigned to the agent's Behavior Parameters.

## Built with

- [Unity](https://unity.com/) 2022.3.12f1
- [ML-Agents](https://github.com/Unity-Technologies/ml-agents)
- Car controller: PROMETEO Car Controller (Asset Store), plus city and car asset packs from the Asset Store (see `Assets/` for their licenses)

## Team Members

- [Livio Vona](https://github.com/livio-24)
- [Giovanni Borrelli](https://github.com/GiovanniBorrelli)
