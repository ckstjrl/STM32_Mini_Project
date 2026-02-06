# STM32 RTC-Based Temperature & Humidity Display System

STM32F429I-DISC1 보드를 기반으로 DHT11 온·습도 센서, I2C LCD, RTC, 외부 인터럽트를 통합하여 환경 정보를 실시간으로 표시하고 사용자 입력에 따라 화면을 전환하는 임베디드 시스템 프로젝트입니다.

![RTC_Digital_Clock](../STM32_Mini_Project/img/RTC_Digital_Clock.JPG)

인터럽트로 화면 전환

![GPIO_Digital_](../STM32_Mini_Project/img/GPIO_Digital_Temp_Humi.JPG)

## 프로젝트 개요

본 프로젝트는 The SSEN 임베디드 스쿨 – 프로세서 구조 및 디바이스 프로그래밍 커리큘럼 종료 후,

학습한 내용을 복습하고 임베디드 시스템의 핵심 요소를 직접 통합·구현하기 위해 진행한 개인 프로젝트입니다.

센서 입력(GPIO), 통신(I2C), 인터럽트, RTC 기반 시간 관리, LCD 출력까지 임베디드 시스템의 전형적인 데이터 흐름을 하나의 프로젝트로 완성하는 것을 목표로 하였습니다.

## 개발 환경

- MCU: STM32F429I-DISC1

- Language: C

- IDE: STM32CubeIDE

- Configuration: STM32CubeMX (.ioc 포함)

## 하드웨어 구성

- 온습도 센서: DHT11

    - GPIO 기반 Single-wire 통신

- LCD 모듈

    - I2C 통신 방식

- 입력 장치
    
    - STM32F429I-DISC1 보드 내장 USER 버튼 (파란 버튼)

## 주요 기능

1. 온·습도 측정 및 LCD 출력

    - DHT11 센서를 통해 현재 온도 / 습도 측정

    - 측정된 데이터를 I2C 방식 LCD에 출력

2. RTC 기반 날짜 및 시간 표시
    - RTC 초기 날짜/시간 설정

    - 실시간으로 현재 날짜 및 시간 갱신

    - 시계 화면에서 LCD에 출력

3. 인터럽트 기반 화면 전환

    - 기본 화면: 시계 화면

    - USER 버튼 입력 시 외부 인터럽트 발생

    - 시계 화면 → 온·습도 화면

    - 온·습도 화면 → 시계 화면

    - 폴링 방식 없이 인터럽트로 상태 전환 구현

## PIN MAP

| Module      | Peripheral | STM32 Pin | Mode           | Description             |
| ----------- | ---------- | --------- | -------------- | ----------------------- |
| DHT11       | GPIO       | PD10      | Input / Output | Single-wire 온·습도 데이터 통신 |
| LCD         | I2C1_SCL   | PB6       | AF Open-Drain  | I2C Clock               |
| LCD         | I2C1_SDA   | PB7       | AF Open-Drain  | I2C Data                |
| USER Button | EXTI       | PA0       | Input          | 화면 전환용 인터럽트             |
| RTC         | RTC        | -         | Internal       | 날짜 및 시간 관리              |

## Peripheral Configuration Summary

- I2C (LCD)

    - Peripheral: I2C1

    - Pins: PB6(SCL), PB7(SDA)

    - Mode: Standard I2C, Open-Drain

    - 용도: 문자열 데이터 LCD 출력

- GPIO (DHT11)

    - Pin: PD10

    - Single-wire 통신

    - 소프트웨어 제어로 입력/출력 모드 전환

- RTC

    - 내부 RTC 사용

    - 시스템 시작 시 초기 시간 설정 후 실시간 갱신

- EXTI

    - Pin: PA0 (USER Button)

    - 버튼 입력 시 인터럽트 발생

    - 화면 상태 전환 처리

## System Flow Diagram

```
[System Boot]
      ↓
[Peripheral Init]
(GPIO / I2C / RTC / EXTI)
      ↓
[Clock Display Mode]
(Date & Time on LCD)
      ↓
[USER Button Interrupt]
      ↓
[Temperature & Humidity Mode]
(DHT11 → LCD)
      ↓
[USER Button Interrupt]
      ↓
[Clock Display Mode]
```

## 요약

STM32F429I-DISC1 기반으로 GPIO, I2C, RTC, 외부 인터럽트를 통합하여 센서 데이터 처리부터 사용자 인터랙션까지 임베디드 시스템의 핵심 동작 흐름을 구현한 프로젝트입니다.

DHT11을 통한 환경 데이터 수집과 RTC 기반 시간 관리를 LCD에 실시간으로 출력하며, 인터럽트 기반 화면 전환을 통해 효율적인 이벤트 처리 구조를 설계하였습니다.