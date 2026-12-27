# 🌐 IPv4 SUBNETTING | VLSM

### Diseño y segmentación de redes mediante máscaras de longitud variable

- [🌐 IPv4 SUBNETTING | VLSM](#-ipv4-subnetting--vlsm)
    - [Diseño y segmentación de redes mediante máscaras de longitud variable](#diseño-y-segmentación-de-redes-mediante-máscaras-de-longitud-variable)
  - [01. OVERVIEW](#01-overview)
  - [02. NETWORK REQUIREMENTS](#02-network-requirements)
    - [Requisitos de direccionamiento](#requisitos-de-direccionamiento)
  - [03. SUBNET CALCULATIONS](#03-subnet-calculations)
    - [Network 01 — 1.500 hosts](#network-01--1500-hosts)
    - [Network 02 — 500 hosts](#network-02--500-hosts)
    - [Network 03 — 500 hosts](#network-03--500-hosts)
  - [04. IP ADDRESS ALLOCATION](#04-ip-address-allocation)
    - [Detailed subnet information](#detailed-subnet-information)
  - [05. NETWORK TOPOLOGY](#05-network-topology)
    - [Visual subnetting structure](#visual-subnetting-structure)
  - [06. VLSM METHODOLOGY](#06-vlsm-methodology)
  - [06. VLSM METHODOLOGY](#06-vlsm-methodology-1)
    - [Workflow](#workflow)
  - [07. TECHNICAL CONCEPTS](#07-technical-concepts)
  - [08. PROJECT CONCLUSION](#08-project-conclusion)
  - [AUTHOR](#author)


---

## 01. OVERVIEW

Este proyecto documenta la segmentación de una red IPv4 mediante **VLSM (Variable Length Subnet Mask)**, aplicando cálculos de direccionamiento, dimensionamiento de subredes y asignación eficiente de bloques IP.

El ejercicio parte de una red principal `140.140.0.0/20`, que se divide en diferentes segmentos según los requisitos de capacidad de cada red.

**Objetivo:** optimizar el espacio de direccionamiento IPv4 mediante una planificación jerárquica de subredes.

## 02. NETWORK REQUIREMENTS

| Parámetro | Valor |
|:---|:---|
| Red principal | `140.140.0.0/20` |
| Máscara inicial | `255.255.240.0` |
| Direcciones totales | 4.096 |
| Subredes solicitadas | 3 |
| Técnica utilizada | VLSM |

### Requisitos de direccionamiento

| Segmento | Hosts requeridos | Prefijo asignado |
|:---|---:|:---:|
| Network 01 | 1.500 | `/21` |
| Network 02 | 500 | `/23` |
| Network 03 | 500 | `/23` |

## 03. SUBNET CALCULATIONS

El dimensionamiento se realiza utilizando potencias de 2 para determinar el número de direcciones necesarias.

### Network 01 — 1.500 hosts

```text
2^11 = 2.048 direcciones
2.048 - 2 = 2.046 hosts utilizables

Prefix: /21
Subnet Mask: 255.255.248.0
```

### Network 02 — 500 hosts

```text
2^9 = 512 direcciones
512 - 2 = 510 hosts utilizables

Prefix: /23
Subnet Mask: 255.255.254.0
```

### Network 03 — 500 hosts

```text
2^9 = 512 direcciones
512 - 2 = 510 hosts utilizables

Prefix: /23
Subnet Mask: 255.255.254.0
```

## 04. IP ADDRESS ALLOCATION

Distribución de los bloques de direcciones dentro de la red principal.

| Segmento | Network Address | CIDR | Subnet Mask |
|:---|:---|:---:|:---|
| Network 01 | `140.140.0.0` | `/21` | `255.255.248.0` |
| Network 02 | `140.140.8.0` | `/23` | `255.255.254.0` |
| Network 03 | `140.140.10.0` | `/23` | `255.255.254.0` |
| Available 01 | `140.140.12.0` | `/23` | `255.255.254.0` |
| Available 02 | `140.140.14.0` | `/23` | `255.255.254.0` |

### Detailed subnet information

| Subnet | First Host | Last Host | Broadcast |
|:---|:---|:---|:---|
| `/21` | `140.140.0.1` | `140.140.7.254` | `140.140.7.255` |
| `/23` | `140.140.8.1` | `140.140.9.254` | `140.140.9.255` |
| `/23` | `140.140.10.1` | `140.140.11.254` | `140.140.11.255` |
| `/23` | `140.140.12.1` | `140.140.13.254` | `140.140.13.255` |
| `/23` | `140.140.14.1` | `140.140.15.254` | `140.140.15.255` |

## 05. NETWORK TOPOLOGY

### Visual subnetting structure

El siguiente diagrama representa la división jerárquica de la red principal y la asignación de los bloques CIDR.

```text
                 140.140.0.0/20
                        |
          +-------------+-------------+
          |                           |
     140.140.0.0/21             140.140.8.0/21
        NETWORK 01               REMAINING SPACE
          |                           |
      1.500 Hosts             +--------+--------+
                              |                 |
                        140.140.8.0/23   140.140.10.0/23
                           NETWORK 02       NETWORK 03
                            500 Hosts        500 Hosts
                              |
                       Remaining blocks
```

## 06. VLSM METHODOLOGY

Procedimiento aplicado durante el ejercicio:

## 06. VLSM METHODOLOGY

| Phase | Process |
|:---:|:---|
| **01** | Network Analysis |
| **02** | Host Calculation |
| **03** | CIDR Assignment |
| **04** | Subnet Allocation |
| **05** | Address Validation |

### Workflow

```text
NETWORK ANALYSIS
       ↓
HOST CALCULATION
       ↓
CIDR ASSIGNMENT
       ↓
SUBNET ALLOCATION
       ↓
VALIDATION
```

**Result:** Optimized IPv4 addressing through VLSM.

## 07. TECHNICAL CONCEPTS

| Concepto | Aplicación |
|:---|:---|
| IPv4 | Direccionamiento lógico |
| CIDR | Notación de prefijos |
| Subnetting | División de redes |
| VLSM | Máscaras de longitud variable |
| Binary Calculation | Cálculo de bits de host |
| Broadcast | Identificación de difusión |
| Network Address | Identificación de subred |

## 08. PROJECT CONCLUSION

La aplicación de VLSM permite diseñar una estructura de direccionamiento IPv4 adaptada a las necesidades de cada segmento.

Mediante la asignación de bloques de diferentes tamaños se consigue una distribución organizada, aprovechando el espacio disponible y facilitando futuras ampliaciones de la infraestructura.

---

## AUTHOR

**MasofieDeploy**

*Networking · Infrastructure · IT Learning*