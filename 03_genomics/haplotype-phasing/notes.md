# 하플로타입 구분(haplotype phasing): WGS 데이터에서 두 copy 를 가르는 방법

공부한 날짜:
참고 자료: 노트북마다 끝의 `## 출처` 절(연구 논문 · 교과서 위주). 노트북마다 맨 위에 약어 사전이 있습니다.

이 저장소의 노트북은 예시 자료(example data)만 씁니다.

## 왜 공부했나

WGS 데이터에서 두 allele 을 어떻게 갈라 변이를 탐색하는지(phasing), 알고리즘의 원리와 그 방식을 택한 이유까지 기초부터 이해하려고.

## 진도

| | 주제 | 실습 | 끝낸 날 |
|---|---|---|---|
| H1 | 기초: genotype 과 haplotype, VCF 의 `0/1` 과 `0|1`, phase set, phasing 이 왜 필요한가(cis/trans, 복합 이형접합, 종양의 두 번째 타격, allele 별 copy 수) | `lab01_genotype-vs-haplotype.ipynb` | |
| H2 | read 로 phasing: read 가 이형접합 자리를 잇는 원리, 블록 길이, read 를 두 무리로 나누는 문제(MEC), WhatsHap 의 동적 계획법, HapCUT2 의 그래프 자르기, long read · Hi-C | `lab02_read-based-phasing.ipynb` | |
| H3 | 집단 정보로 phasing: 연관 불균형(LD), Li & Stephens 모자이크 모형, 은닉 마르코프 모형(HMM) 기초부터, SHAPEIT · Eagle · Beagle | `lab03_population-phasing.ipynb` | |
| H4 | 가족(trio) 정보로 phasing: 멘델 법칙, 정해지는 자리와 못 정하는 자리 | `lab04_trio-phasing.ipynb` | |
| H5 | 실제 WGS 파이프라인과 암 응용: 방법 섞기, 정확도 지표(switch error · 블록 N50), Battenberg 의 allele 별 copy 수, 단일세포 haplotype 별 copy 수, 체세포 변이를 부모 copy 에 붙이기 | `lab05_pipelines-and-cancer.ipynb` | |

## 핵심 내용

## 막힌 곳과 해결

## 더 볼 것
