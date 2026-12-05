---
title: "Area Calc Unit (Ko/En)"
type: "HDA · SOP"
version: "v1.0"
houdini: "21.0.596"
license: "Free — Non-Commercial"
download: "area-calc-unit/Area_Calc_Unit.hda"
date: 2026-12-05T09:20:00
topics: [HDA, SOP, UTILITY]
summary: "Houdini HDA that measures the surface area of each piece and can rescale every piece to a unit area."
summaryShort: "Measure each piece's area, or rescale all pieces to a unit area."
---

조각(piece)마다 표면적을 계산하고, 필요하면 모든 조각을 같은 면적, 즉 1(Unit)로 맞춰주는 SOP HDA입니다.

A SOP HDA that measures the surface area of each piece and, when needed, rescales every piece to the same area: a unit area of 1.

크기가 제각각인 Geometry를 다룰 때, 각 조각의 크기를 `area` Attribute로 바로 확인하거나 모든 조각을 동일한 크기 기준으로 정리할 수 있습니다.

When you work with pieces of very different sizes, you can read each piece's size straight from the `area` attribute, or normalise all pieces to the same scale.

> **`name` Attribute가 반드시 필요합니다.** 이 HDA는 `name` Attribute를 기준으로 조각을 구분합니다. 연결하기 전에 입력 Geometry에 조각마다 `name` Attribute가 있는지 확인하세요(예: Assemble SOP의 *Create Name Attribute*).
>
> **A `name` attribute is required.** The HDA identifies pieces by their `name` attribute. Make sure every piece of the input geometry has one before connecting it (e.g. *Create Name Attribute* on the Assemble SOP).

## 사용 방법

## How it works

1. **Calculate** — 조각별 표면적을 `area` Attribute에 기록합니다. Geometry의 형태와 크기는 바뀌지 않습니다.

   **Calculate** writes each piece's surface area to the `area` attribute. The geometry itself is left unchanged.

2. **To Unit** — 각 조각을 자신의 중심을 기준으로 균일하게 스케일해, 모든 조각의 표면적이 1이 되도록 맞춥니다.

   **To Unit** scales each piece uniformly around its own centre so that every piece ends up with a surface area of 1.

![Calculate — area values per piece in the Geometry Spreadsheet](./area-calc-unit/images/calculate.webp)

*Calculate — 조각별 `area` 값을 Geometry Spreadsheet에서 확인*

*Calculate — per-piece `area` values in the Geometry Spreadsheet*

![To Unit — every piece rescaled to a unit area](./area-calc-unit/images/to-unit.webp)

*To Unit — 모든 조각을 면적 1 기준으로 스케일*

*To Unit — every piece rescaled to a unit area*

## 파라미터

## Parameters

| Parameter | 설명 / Description |
|---|---|
| **Output** | `Calculate`: 면적만 계산<br>`Calculate`: measure the area only<br>`To Unit`: 모든 조각을 면적 1로 스케일<br>`To Unit`: rescale every piece to a unit area |
| **Multiply Scale** | To Unit에서 사용하는 스케일 배수. 기본값 1이면 면적이 1이 되고, 값 *s*를 넣으면 면적이 *s*²가 됩니다.<br>Scale multiplier for To Unit. At the default of 1 each piece's area becomes 1; a value of *s* gives an area of *s*². |

## 출력 Attribute

## Output attributes

| Attribute | 설명 / Description |
|---|---|
| `area` | 조각의 표면적<br>Surface area of the piece |
| `srarea` | 표면적의 제곱근 — To Unit 스케일 계산에 사용<br>Square root of the area, used to compute the To Unit scale |

## 설치

## Install

1. `Area_Calc_Unit.hda`를 Houdini에 설치합니다(*Assets › Install Asset Library*).

   Install `Area_Calc_Unit.hda` in Houdini (*Assets › Install Asset Library*).

2. 조각마다 `name` Attribute가 있는 Geometry 뒤에 연결합니다.

   Connect it after geometry that has a `name` attribute on every piece.

3. Output을 `Calculate` 또는 `To Unit`으로 선택합니다.

   Set Output to `Calculate` or `To Unit`.

## 파일

## Files

- [`Area_Calc_Unit.hda`](./area-calc-unit/Area_Calc_Unit.hda) — HDA

  HDA

- [`Area_Calc_Unit_example.hipnc`](./area-calc-unit/Area_Calc_Unit_example.hipnc) — 예제 프로젝트

  Example project

## 변경 내역

## Changelog

- **v1.0** — 첫 배포.

  Initial release.

영문 작성은 AI의 도움을 받아 작성되었습니다.
English translation was written with the help of AI.
