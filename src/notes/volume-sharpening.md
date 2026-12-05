---
title: "Pyro Post-Processing: Volume Sharpening and Kernel Normalization (Ko/En)"
num: "002"
date: 2026-12-05
houdini: "21.0.596"
cover: volume-sharpening/images/noise.png
example: volume-sharpening/YFX_Volume_Sharpening_example.hipnc
topics: [PYRO, VOLUME, CONVOLUTION]
summary: "How a lower center weight can produce stronger volume sharpening."
summaryShort: "Why a lower kernel center weight sharpens a volume more."
---

## 01. 실험 배경

## 01. Motivation

회사에서 Pyro 작업을 진행하던 중, 슈퍼바이저가 Post-process 단계의 Upres 방법으로 Volume Sharpening을 제안하고 관련 내용을 공유해 주었다. 이번 노트는 그 내용을 직접 테스트해 보며 정리한 기록이다.

While working on a pyro shot at work, my supervisor suggested volume sharpening as a post-process upres step and shared some notes on it. This note is my write-up of testing that idea.

Pyro Upres 과정에서 기존 Density 디테일을 강조하기 위해 Volume Sharpening을 활용했다. 자연스러운 경계는 가능하면 시뮬레이션 단계에서 확보하는 것이 좋다. 이번 노트에서는 실제 프로젝트 캐시 대신 절차적 Density를 이용해 필터 자체의 효과를 분리하여 살펴본다.

During pyro upres, I found volume sharpening useful for refining existing density detail. Ideally, edge detail should be developed during simulation. Post-processing cannot recover turbulence that was never resolved. This note isolates the sharpening operation using procedural density fields rather than a production pyro cache.

## 02. Pixel에서 Voxel로

## 02. From pixels to voxels

<p><img class="img-sm" src="./volume-sharpening/images/kernel-2d.png" alt="Standard 2D kernel"></p>

*2D Kernel*

*Standard 2D kernel*

Convolution은 주변 샘플에 가중치를 적용하여 합산하는 연산이다. 3×3×3 Volume Kernel은 27개 가중치를 사용한다. 참고 설정은 중심 12, 면을 공유하는 6개 Voxel −1, 모서리를 공유하는 12개 Voxel −0.1, 꼭짓점을 공유하는 8개 Voxel 0이다.

A convolution combines neighboring samples with weighted coefficients. In three dimensions, a 3×3×3 kernel contains 27 weights. The reference configuration uses a center weight of 12, six face neighbors at −1, twelve edge neighbors at −0.1, and eight corners at zero.

![Reference 3D kernel](./volume-sharpening/images/kernel-3d.png)

*실제 참고 Kernel*

*Reference 3D kernel*

Volume Convolve 3×3×3 SOP에서 Source Group은 `@name=density`, Normalize Kernel은 ON, Combine Operation은 Add로 설정했다.

The tested SOP is Volume Convolve 3×3×3, with Source Group `@name=density`, Normalize Kernel enabled and Combine Operation set to Add.

## 03. 실험 구성 및 관찰

## 03. Test setup and observations

동일한 Base Volume에서 Smooth Density와 Noise Density를 생성한다. 각 필드를 원본과 Volume Convolve 1회 적용 결과로 분기하고 Transform으로 나란히 배치했다. 최종 스크린샷에서는 추가 Strength 보간과 반복 적용을 제거했다.

Two procedural fields branch from the same base volume: a smooth density sphere and a noise-modulated density sphere. Each branches into an original output and a single Volume Convolve output, then is translated for side-by-side viewing. No additional strength blend or repeated convolution is used in the final screenshots.

![Smooth density comparison](./volume-sharpening/images/smooth.png)

*Figure 1. 왼쪽 원본, 오른쪽 필터 적용. 시각적 차이가 작다. 파라미터 창은 B 브랜치를 표시하므로 A의 중심값은 이 이미지로 확인할 수 없다.*

*Figure 1. Smooth density: original (left), filtered (right). The visible difference is subtle. The parameter pane shows the B branch, so the A kernel center value cannot be established from this screenshot.*

![Noise density comparison, earlier center 12 test](./volume-sharpening/images/noise-center12.png)

*Figure 2. 앞선 Center 12 비교. 설정값은 실험 대화에 근거하며 이미지 자체에서는 확인되지 않는다.*

*Figure 2. Earlier noise comparison, reported center 12. The kernel pane is not visible; the value is based on the test discussion.*

![Noise density comparison, center 8](./volume-sharpening/images/noise.png)

*Figure 3. Center 8, Normalize ON. 오른쪽에서 내부 Density 대비와 외곽의 불규칙한 디테일이 더 뚜렷하다.*

*Figure 3. Noise density: original (left), filtered (right). Center 8, normalization enabled. Small-scale internal contrast and edge irregularity are more visible.*

Smooth Density에서는 변화가 작았지만 Noise Density에서는 기존의 국소적인 변화가 강조되었다. 중심값을 12에서 8로 낮췄을 때 시각적으로 더 강한 Sharpening을 확인했다. 이는 Viewport 관찰이며 Voxel 수치 측정 결과는 아니다.

The smooth field shows little visible change, while the noise field provides more local density variation for the filter to amplify. Reducing the center weight from 12 to 8 produced a noticeably stronger visual result in the noise test. These are qualitative viewport observations, not measured voxel statistics.

## 04. 중심값을 낮추면 왜 더 강해질까?

## 04. Why a smaller center weight can sharpen more

C를 중심 가중치, D를 중심 Density, F를 면을 공유하는 6개 샘플, E를 모서리를 공유하는 12개 샘플이라고 하자. 가중치 합으로 정규화한다고 가정하면 Kernel 합은 C − 7.2이다.

Let C be the center weight, D the center density, F the six face samples and E the twelve edge samples. Under sum-based normalization:

<p class="formula">D′ = ( C·D − ΣF − 0.1·ΣE ) ⁄ ( C − 7.2 )</p>

원본 대비 보정량으로 다시 쓰면 다음과 같다. 동일한 입력에 대한 보정량은 Kernel 합 C − 7.2에 반비례한다.

Equivalently, the correction to the original is:

<p class="formula">D′ − D = ( 7.2·D − ΣF − 0.1·ΣE ) ⁄ ( C − 7.2 )</p>

| 중심값<br>Center | Kernel 합<br>Kernel sum | 상대 보정량<br>Relative correction |
|---:|---:|---:|
| 12 | 4.8 | 1.00× |
| 10 | 2.8 | 1.71× |
| 9 | 1.8 | 2.67× |
| 8 | 0.8 | 6.00× |

6배는 전체 Density나 체감 선명도가 아닌 이론적인 보정량의 비율이다. Houdini 21.0.596의 실제 정규화 연산은 아직 수치 검증하지 않았다. 10과 9는 실험 결과가 아닌 이론 비교값이다.

For the same input field, this model predicts a sixfold increase in the **correction**, not in total density or perceived sharpness. The actual normalization behavior has not yet been measured in Houdini 21.0.596. Values 10 and 9 are theoretical comparisons, not completed tests.

## 05. 인터랙티브 그래프

## 05. Interactive kernel lab

한 축으로만 변화하는 Density를 가정하면 3D Kernel의 보정 계수는 1.4 ⁄ (C − 7.2)로 축소된다. 중심값과 Falloff Width를 직접 조절해 보자. Clamp는 별도의 후처리 연산을 설명하기 위한 옵션이다.

For a field varying along only one axis, the 3D kernel reduces to a 1D correction with coefficient 1.4 ⁄ (C − 7.2). Adjust center weight and falloff width to explore the response. The clamp option illustrates a separate post-filter operation.

<iframe class="embed" src="./volume-sharpening/interactive-density.html" title="Interactive kernel normalization" loading="lazy"></iframe>

[인터랙티브 그래프 새 창에서 열기 / Open interactive graph](./volume-sharpening/interactive-density.html)

## 06. 결론 및 한계

## 06. Limitations and conclusion

Sharpening은 기존 Density 대비를 강조하며 불필요한 Noise도 증폭할 수 있다. 중심값이 7.2에 가까워지면 이론적인 보정량이 급격히 증가하여 음수 Density나 Overshoot가 발생할 수 있다. 이번 예제에서는 8이 시각적으로 더 효과적이었지만 모든 Pyro에 적합한 값은 아니다. 실제 Upres 캐시, 시간적 안정성, 음수 Density 및 Volume Sharpen 방식의 비교는 후속 실험으로 남겨둔다.

Sharpening amplifies existing spatial contrast, including unwanted noise. As C approaches 7.2 from above, the theoretical correction becomes very large; negative density and overshoot may occur. The best center weight depends on the field and voxel size. Center 8 worked better visually in this example, not necessarily in every pyro cache. Actual upres, temporal consistency, negative density and the alternative Volume Sharpen method remain to be tested.

## 07. 예제 파일

## 07. Example File

이번 테스트에 사용한 Houdini 예제 파일이다. Smooth / Noise Density 두 필드와 각각의 Volume Convolve 3×3×3 비교 셋업이 들어 있다.

The Houdini example file used for this test, with the smooth and noise density fields and their Volume Convolve 3×3×3 comparisons.

- [`YFX_Volume_Sharpening_example.hipnc`](./volume-sharpening/YFX_Volume_Sharpening_example.hipnc) — Houdini 21.0.596 (Non-Commercial)

## 참고 자료

## References

- [SideFX — Volume Convolve 3×3×3](https://www.sidefx.com/docs/houdini/nodes/sop/volumeconvolve3.html)
- [Wikipedia — Kernel (image processing)](https://en.wikipedia.org/wiki/Kernel_(image_processing))

*슈퍼바이저와의 대화에서 시작한 테스트이며, 스크린샷은 개인적으로 진행한 절차적 테스트 결과입니다.*

*Inspired by a discussion with my supervisor. Screenshots are from my personal procedural test.*

영문 작성은 AI의 도움을 받아 작성되었습니다.
English translation was written with the help of AI.
