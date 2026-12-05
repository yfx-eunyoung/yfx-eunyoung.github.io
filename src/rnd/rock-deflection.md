---
title: "Rock Deflection — SDF-Based Velocity Field & Flow Recovery (Ko/En)"
num: "R/01"
art: pat-c
cover: rock-deflection/images/sdf-recovery.webp
example: rock-deflection/YFX_Rock_Deflection_v03.hipnc
date: 2026-12-05T08:25:00
houdini: "21.0.596"
topics: [VEX, SDF, VELOCITY FIELD]
summary: "Building a custom SDF-based velocity field that steers particles around rocks and recovers the flow behind them."
summaryShort: "A custom SDF velocity field that deflects flow around rocks and recovers it behind them."
---

## 01. Inspiration

이번 테스트는 매주 진행하는 FX 기술 스터디에서 읽은 Wētā의 Lagrangian Wave 연구를 다룬 [아티클](https://80.lv/articles/hypnotizing-fluid-simulation-based-on-w-t-s-research-on-lagrangian-waves)에서 출발했다. 장애물 주변의 물 흐름을 제어하는 방식이 특히 흥미로웠다. 이번에는 전체 Water Simulation을 재현하기보다, 간단한 Collision Object를 감싸며 흐르는 Custom Velocity Field를 직접 구성해 보고자 한다.

This study started from an [article about Wētā’s research on Lagrangian waves](https://80.lv/articles/hypnotizing-fluid-simulation-based-on-w-t-s-research-on-lagrangian-waves), which I read as part of my weekly FX study. Rather than recreating a full water simulation, I set out to build a simple custom velocity field that flows around collision objects.

단순한 2D 장애물에서 시작해 3D 공간과 다양한 형태의 장애물로 범위를 넓혔다. 확장하면서 먼저 장애물을 회피하는 흐름을 만들고, 이어서 장애물 후방의 흐름이 다시 복원되는 단계로 셋업을 발전시켜 나갔다.

Starting from a simple 2D obstacle, I extended the setup into 3D with obstacles of different shapes. I developed it in stages: first steering the flow around the obstacles, then recovering the flow behind them.

## 02. Test Setup

먼저 간단한 Collision Geometry 몇 개를 배치한 뒤, Velocity를 부여할 Point Field를 Box 형태로 구성했다.

I first placed a few simple collision objects, then built a box-shaped point field to carry the velocity.

<div class="img-row">
<figure><img src="./rock-deflection/images/collision.webp" alt="Collision geometry and SOP network"><figcaption>Collision geometry and SOP network</figcaption></figure>
<figure><img src="./rock-deflection/images/field.webp" alt="Point-based velocity field"><figcaption>Point-based velocity field</figcaption></figure>
</div>

Field의 모든 Point에는 동일한 초기 Velocity를 부여했다.

Every point in the field starts with the same initial velocity.

```vex
v@v = set(2, 0, 0);
```

실제 Fluid Solver 대신 SOP 기반 Particle Advection을 사용해 Velocity Field 자체의 영향을 관찰했다.

I used SOP-based particle advection rather than a fluid solver to isolate the effect of the velocity field.

## 03. Base Flow

`01_BASE_FLOW`

먼저 Top View 기준으로, Collision 처리 없이 Particle이 +X 방향으로 이동하며 장애물을 그대로 통과하는 기본 셋업을 만들었다.

As a baseline, I set up the flow in top view with no collision handling: particles travel along +X and pass straight through the rocks.

![SOP advection VEX](./rock-deflection/images/base-vex.webp)

*SOP advection VEX*

각 Particle은 가장 가까운 Field Point의 Velocity를 샘플링한다. Field Point가 0.35 이내에 없으면 기본 Velocity를 사용한다. 프레임당 네 번의 적분 스텝을 사용하며, Reference SDF로 내부 통과 이력을 기록한다.

Each particle samples the nearest field point within 0.35 units, otherwise using the base velocity. Four integration steps per frame are used. A reference SDF records penetration history.

- Cyan: 내부 통과 기록 없음

  Cyan: No recorded penetration.

- Red: 한 번 이상 내부 통과

  Red: At least one recorded penetration.

## 04. Collision Avoidance

`02_AVOIDANCE`

다양한 형태의 장애물에 적용하기 위해 SDF Distance와 Gradient를 사용했다. Velocity와 표면 Normal의 Dot Product가 음수일 때 내부를 향하는 성분을 거리 기반 Falloff와 함께 제거한다.

To support different collision shapes, I used the SDF distance and gradient. When the dot product between velocity and the surface normal is negative, the inward component is reduced using a distance-based falloff.

```vex
float dist = volumesample(1, "surface", @P);
vector grad = volumegradient(1, "surface", @P);
float falloff = 1.0 - smooth(0.0, chf("influence"), dist);
if (length(grad) > 0.0001)
{
    vector n = normalize(grad);
    float approach = dot(v@v, n);
    if (approach < 0.0)
        v@v -= approach * n * falloff;
}
```

![Collision avoidance — perspective view](./rock-deflection/images/avoidance.webp)

*Collision avoidance — perspective view*

![Collision avoidance — top view](./rock-deflection/images/avoidance-top.webp)

*Collision avoidance — top view*

장애물을 우회하는 흐름을 만들었지만 후방에 빈 공간이 남았다. 내부를 향하는 Velocity를 줄이는 것만으로는 분리된 흐름을 다시 합칠 수 없었다.

The flow moved around the obstacles, but gaps remained downstream. Reducing inward velocity alone did not bring the separated flow back together.

## 05. Recovery

`03_RECOVERY`

장애물 후방에서 분리된 흐름을 다시 중앙 방향으로 유도하기 위해 Recovery를 추가했다. 기본 Flow Direction과 SDF Normal의 Dot Product로 후방 영역을 구분하고, Normal의 횡방향 성분을 반전시켰다.

I added a recovery layer to guide the separated flow back toward the center. The dot product between the base flow direction and the SDF normal identifies the downstream region, and the lateral component of the normal is reversed.

```vex
float dist = volumesample(1, "surface", @P);
vector grad = volumegradient(1, "surface", @P);
vector flow_dir = set(1, 0, 0);
if (dist > 0.0 && length(grad) > 0.0001)
{
    vector n = normalize(grad);
    float facing = dot(flow_dir, n);
    float back_mask = smooth(0.0, 0.7, facing);
    float falloff = 1.0 - smooth(0.0, chf("radius"), dist);
    vector lateral = n - facing * flow_dir;
    vector recovery = -lateral * chf("strength") * back_mask * falloff;
    float inward = dot(recovery, n);
    if (inward < 0.0)
        recovery -= inward * n;
    v@v += recovery;
}
```

초기에는 전체 Velocity를 표면에 투영하면서 일부 Particle이 정체되는 문제가 생겼다. 이를 해결하기 위해 새로 더해지는 Recovery Vector에만 투영을 적용해 보았다.

An earlier test projected the entire velocity onto the surface, which caused some particles to stall. To address this, I tried applying the projection only to the recovery vector.

![Initial recovery — perspective view](./rock-deflection/images/recovery.webp)

*Initial recovery — perspective view*

![Initial recovery — top view](./rock-deflection/images/recovery-top.webp)

*Initial recovery — top view*

하지만 Recovery Radius와 Strength를 증가시켜도 기대했던 만큼 흐름이 복원되지 않았다. 이에 계산에 사용되는 SDF 정보를 확인하기 시작했다.

However, increasing the recovery radius and strength did not produce the expected recovery. This led me to investigate the SDF itself.

## 06. SDF Recovery

`04_SDF_RECOVERY`

초기 SDF의 Voxel Size는 0.1, Exterior Band Voxels는 3이었다. 표면 외부의 거리 정보 범위는 약 0.3 units로, Recovery Radius 2.0보다 작았다. Narrow Band 외부에서는 일정한 Background Value로 인해 Gradient가 0인 영역이 발생한다.

The initial SDF had a voxel size of 0.1 and an exterior band of three voxels. Its exterior distance range was approximately 0.3 units, smaller than the recovery radius of 2.0. Outside the narrow band, the constant background value creates regions without a usable gradient.

| Parameter | Recovery | SDF Recovery |
|---|---:|---:|
| Voxel Size | 0.1 | 0.1 |
| Exterior Band Voxels | 3 | 25 |
| Exterior Band Distance | 0.3 | 2.5 |
| Recovery Radius | 2.0 | 2.0 |
| Recovery Strength | 10 | 10 |

Recovery 알고리즘은 유지하고 Exterior Band를 25로 확장했다. 이전 실습에서는 이 변경 이후 후방 흐름이 다시 모이는 움직임을 확인했다. 다만 이번 비교 이미지에서도 빈 공간과 일부 내부 통과 이력이 남아 있어 완전한 복원이나 충돌 방지를 의미하지는 않는다.

I extended the exterior band to 25 voxels without changing the recovery algorithm. In the earlier test, this allowed the downstream flow to converge. The comparison images still show gaps and some penetration history, so this does not demonstrate complete recovery or collision prevention.

![SDF recovery — perspective view](./rock-deflection/images/sdf-recovery.webp)

*SDF recovery — perspective view*

![SDF recovery — top view](./rock-deflection/images/sdf-recovery-top.webp)

*SDF recovery — top view*

Collision Avoidance와 Recovery가 동일한 SDF를 사용하므로 Narrow Band 변경은 두 계산 모두에 영향을 준다.

Both collision avoidance and recovery use the same SDF, so changing the band affects both calculations.

## 07. SDF Resolution

Exterior Band의 물리적 범위를 가능한 한 비슷하게 유지하고 Voxel Size를 변경했다.

I changed the voxel size while keeping the physical exterior band distance approximately consistent.

| Test | Voxel Size | Exterior Band | Distance |
|---|---:|---:|---:|
| Fine | 0.05 | 50 | 2.5 |
| Standard | 0.1 | 25 | 2.5 |
| Coarse | 0.2 | 13 | 2.6 |

### Fine Resolution

`05_FINE_RESOLUTION`

![Fine resolution — SDF settings](./rock-deflection/images/fine-settings.webp)

*Fine resolution — SDF settings*

![Fine resolution — perspective view](./rock-deflection/images/fine.webp)

*Fine resolution — perspective view*

![Fine resolution — top view](./rock-deflection/images/fine-top.webp)

*Fine resolution — top view*

### Coarse Resolution

`05_COARSE_RESOLUTION`

![Coarse resolution — perspective view](./rock-deflection/images/coarse.webp)

*Coarse resolution — perspective view*

![Coarse resolution — top view](./rock-deflection/images/coarse-top.webp)

*Coarse resolution — top view*

해상도에 따라 Particle 분포가 달라졌지만, 높은 해상도가 모든 충돌 문제를 해결하지는 않았다. Point Field의 샘플링 간격과 Advection 방식도 결과에 영향을 준다. Exterior Band Distance 및 Interior Band의 물리적 범위도 완전히 동일하지 않아 해상도만의 영향으로 단정할 수 없다.

Particle distributions changed with resolution, but a finer SDF did not eliminate all collision issues. Point-field sampling and advection also influence the result. The physical exterior and interior band distances are not identical, so the differences cannot be attributed exclusively to resolution.

## 08. Evaluation

| Metric | Definition |
|---|---|
| Penetration Fraction | 한 번 이상 내부를 통과한 Particle 비율<br>Fraction of particles with at least one sampled penetration |
| Stall Fraction | 한 번 이상 Speed가 0.2 미만인 Particle 비율<br>Fraction of particles with at least one sampled speed below 0.2 |

모든 테스트에서 동일한 Reference SDF를 사용했다. 두 지표는 발생 이력을 측정하며 지속 시간은 측정하지 않는다. 이번 글에서는 실제 측정 수치가 아닌 시각적 결과를 중심으로 비교했다.

All tests use the same reference SDF. These metrics record whether an event occurred, not its duration. This note focuses on visual comparisons rather than numerical results.

## 09. Conclusion

이번 테스트를 통해 Collision Avoidance, Flow Recovery, SDF Narrow Band와 Resolution이 서로 어떻게 연결되는지 살펴볼 수 있었다. 특히 알고리즘이 예상대로 작동하지 않을 때 파라미터뿐 아니라 계산에 필요한 데이터의 유효 범위를 확인하는 것이 중요했다.

This study explored the relationship between collision avoidance, flow recovery, SDF narrow bands and resolution. When an algorithm did not behave as expected, checking the valid range of the underlying data was as important as adjusting its parameters.

이번 방식은 물리적으로 정확한 Fluid Simulation이 아니라 제어 가능한 Custom Velocity Field를 탐구하는 과정이었다. 향후 POP과 Pyro에 적용하여 실제 FX 작업에서의 활용 가능성을 살펴보고자 한다.

The goal was not to reproduce a physically accurate fluid simulation, but to explore a controllable custom velocity field. In future studies, I would like to explore its application to POP and Pyro workflows.

## 10. Example File

이번 테스트에 사용한 Houdini 예제 파일이다. `01_BASE_FLOW`부터 `05_FINE_RESOLUTION` · `05_COARSE_RESOLUTION`까지, 글에서 다룬 각 단계의 셋업이 그대로 들어 있다.

The Houdini example file used for these tests. It includes every stage covered in this note, from `01_BASE_FLOW` to `05_FINE_RESOLUTION` and `05_COARSE_RESOLUTION`.

- [`YFX_Rock_Deflection_v03.hipnc`](./rock-deflection/YFX_Rock_Deflection_v03.hipnc) — Houdini 21.0.596 (Non-Commercial)

영문 작성은 AI의 도움을 받아 작성되었습니다.
English translation was written with the help of AI.
