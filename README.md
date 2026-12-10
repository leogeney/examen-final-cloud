<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:232F3E,50:FF9900,100:FFB84D&height=230&section=header&text=CloudComputing%20Electiva%20S.A.&fontSize=42&fontColor=ffffff&animation=fadeIn&fontAlignY=36&desc=Infraestructura%20como%20C%C3%B3digo%20en%20AWS&descAlignY=58&descSize=18" width="100%"/>

<a href="https://github.com/leogeney/examen-final-cloud">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&duration=2800&pause=900&color=FF9900&center=true&vCenter=true&width=720&lines=6+stacks+de+CloudFormation+%E2%98%81%EF%B8%8F;Deploy+autom%C3%A1tico+desde+main+%F0%9F%9A%80;ALB+%2B+Auto+Scaling+%2B+Warm+Pool+%E2%9A%96%EF%B8%8F;Destroy+con+un+solo+clic+%F0%9F%A7%B9;GitFlow+con+Pull+Requests+aprobados+%E2%9C%85" alt="Typing SVG"/>
</a>

<br/>

[![Deploy](https://github.com/leogeney/examen-final-cloud/actions/workflows/deploy.yml/badge.svg)](https://github.com/leogeney/examen-final-cloud/actions/workflows/deploy.yml)
[![Destroy](https://github.com/leogeney/examen-final-cloud/actions/workflows/destroy.yml/badge.svg)](https://github.com/leogeney/examen-final-cloud/actions/workflows/destroy.yml)

![AWS](https://img.shields.io/badge/AWS-us--east--1-FF9900?style=for-the-badge&logo=amazonwebservices&logoColor=white)
![CloudFormation](https://img.shields.io/badge/CloudFormation-6_stacks-E7157B?style=for-the-badge&logo=amazonwebservices&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-CI%2FCD-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![GitFlow](https://img.shields.io/badge/GitFlow-main_%7C_develop_%7C_feature%2F*-F05032?style=for-the-badge&logo=git&logoColor=white)

![Amazon S3](https://img.shields.io/badge/Amazon_S3-569A31?style=flat-square&logo=amazons3&logoColor=white)
![IAM](https://img.shields.io/badge/IAM-DD344C?style=flat-square&logo=amazonwebservices&logoColor=white)
![EC2](https://img.shields.io/badge/EC2-FF9900?style=flat-square&logo=amazonec2&logoColor=white)
![ELB](https://img.shields.io/badge/Application_Load_Balancer-8C4FFF?style=flat-square&logo=awselasticloadbalancing&logoColor=white)
![Lambda](https://img.shields.io/badge/Lambda-FF9900?style=flat-square&logo=awslambda&logoColor=white)
![Apache](https://img.shields.io/badge/Apache-D22128?style=flat-square&logo=apache&logoColor=white)
![YAML](https://img.shields.io/badge/YAML-CB171E?style=flat-square&logo=yaml&logoColor=white)

<br/>

**Examen Final · Cloud Computing · Ingeniería de Sistemas · UFPSO**

*Docente: Wilder Andrés Duarte Neira*

</div>

---

## 📖 ¿Qué es este proyecto?

> [!NOTE]
> **CloudComputing Electiva S.A.** pasó de crear recursos a mano en la consola de AWS a un modelo **100 % automatizado**. Toda la infraestructura vive en este repositorio como código y se crea o se destruye con un solo workflow.

- ☁️ **Aprovisionamiento** completo con **AWS CloudFormation**, organizado en 6 stacks.
- 🚀 **Despliegue automático** con **GitHub Actions**, solo desde `main`.
- 🌐 **EC2 estática con Elastic IP** que descarga la web desde S3 y deja logs del despliegue.
- ⚖️ **Arquitectura escalable**: ALB, Target Group, Launch Template, Auto Scaling Group y Warm Pool.
- 🔁 **Versiones del Launch Template** (v1 → v2) para actualizaciones controladas.
- ⏰ **Acciones programadas** de incremento y reducción de capacidad.
- 🧹 **Destrucción completa** con un workflow independiente.

---

## 👥 Integrantes

<div align="center">

| | Integrante | Código | Stacks | Workflow |
|:---:|:---|:---:|:---|:---:|
| 🟠 | **Leonardo Geney** | `0192210` | `s3.yml` · `iam.yml` · `ec2.yml` | 🚀 `deploy.yml` |
| 🟣 | **Jesús Ojeda** | `0192136` | `security.yml` · `alb-asg.yml` · `automation.yml` | 🧹 `destroy.yml` |

<a href="https://github.com/leogeney/examen-final-cloud/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=leogeney/examen-final-cloud" alt="Contribuidores"/>
</a>

</div>

---

## 🏗️ Arquitectura

```mermaid
flowchart LR
    U(["👥 Usuarios<br/>Internet"]) -->|HTTP 80| IGW["🌐 Internet Gateway"]

    subgraph AWS["☁️ AWS · us-east-1"]
      subgraph VPC["🟪 VPC por defecto"]
        IGW
        ALB["⚖️ Application Load Balancer<br/>ALB-Jesus-Ojeda"]
        TG["🎯 Target Group<br/>health check /"]
        subgraph ASG["🔁 Auto Scaling Group · mín 2 · máx 4"]
          A["🖥️ EC2 web · AZ A"]
          B["🖥️ EC2 web · AZ B"]
          WP["💤 Warm Pool<br/>instancias detenidas"]
        end
        EIP["📌 Elastic IP"] --> EC2S["🖥️ EC2-Leonardo-Geney<br/>Apache + UserData"]
      end
      S3[("🪣 S3 privado<br/>app/ · logs/deploy/ · logs/debug/")]
      IAM["🔐 IAM Role + Instance Profile<br/>s3:GetObject · s3:PutObject"]
      LT["📄 Launch Template v1 → v2"]
      LAM["λ Lambda LTv2"]
      SCH["⏰ 4 acciones programadas"]
    end

    IGW --> ALB --> TG
    TG --> A
    TG --> B
    IGW --> EIP
    EC2S -.->|"descarga app.zip y sube logs"| S3
    A -.->|logs| S3
    B -.->|logs| S3
    IAM -.->|"permisos mínimos"| EC2S
    LAM --> LT --> ASG
    SCH --> ASG

    classDef aws fill:#FF9900,stroke:#232F3E,color:#111,font-weight:bold;
    classDef net fill:#8C4FFF,stroke:#5A2DB8,color:#fff;
    classDef sto fill:#7AA116,stroke:#4F6B0E,color:#fff;
    classDef sec fill:#DD344C,stroke:#9B1F33,color:#fff;
    classDef idle fill:#E5E7EB,stroke:#9CA3AF,color:#374151;
    class A,B,EC2S,EIP,LT,LAM,SCH aws;
    class IGW,ALB,TG net;
    class S3 sto;
    class IAM sec;
    class WP idle;
```

<details>
<summary><b>🔎 ¿Cómo viaja una petición? (clic para ver)</b></summary>

1. El usuario entra por el **DNS del ALB** o por la **Elastic IP** de la EC2 estática.
2. El tráfico pasa por el **Internet Gateway** y entra a la VPC.
3. El **ALB** recibe la petición en el puerto 80 y la envía al **Target Group**.
4. El Target Group reparte las peticiones entre las instancias **sanas** del ASG, una en cada zona de disponibilidad.
5. Si una instancia falla el *health check*, el ALB deja de enviarle tráfico y el **ASG la reemplaza**, primero con una del **Warm Pool**, que ya está preparada.

</details>

---

## 🧱 Los 6 stacks

| # | Stack en AWS | Archivo | Qué crea | Responsable |
|:---:|:---|:---|:---|:---:|
| 1️⃣ | `S3-Leonardo-Geney` | `templates/s3.yml` | Bucket privado con `app/`, `logs/deploy/` y `logs/debug/` | 🟠 Leonardo |
| 2️⃣ | `IAM-Leonardo-Geney` | `templates/iam.yml` | Política de mínimo privilegio, rol e Instance Profile | 🟠 Leonardo |
| 3️⃣ | `SecurityGroups-Jesus-Ojeda` | `templates/security.yml` | SG del ALB, SG de la EC2 estática y SG de las instancias web | 🟣 Jesús |
| 4️⃣ | `EC2-Leonardo-Geney` | `templates/ec2.yml` | EC2 con Elastic IP, Apache, despliegue desde S3 y logs | 🟠 Leonardo |
| 5️⃣ | `ALB-ASG-Jesus-Ojeda` | `templates/alb-asg.yml` | ALB, Target Group, Launch Template, ASG y Warm Pool | 🟣 Jesús |
| 6️⃣ | `Automation-Jesus-Ojeda` | `templates/automation.yml` | 4 acciones programadas y versión 2 del Launch Template | 🟣 Jesús |

```mermaid
flowchart LR
    S3["1️⃣ S3"] --> IAM["2️⃣ IAM"]
    SG["3️⃣ Security"]
    IAM --> EC2["4️⃣ EC2"]
    SG --> EC2
    S3 --> EC2
    IAM --> ALB["5️⃣ ALB-ASG"]
    SG --> ALB
    S3 --> ALB
    ALB --> AUTO["6️⃣ Automation"]

    style S3 fill:#7AA116,color:#fff,stroke:#4F6B0E
    style IAM fill:#DD344C,color:#fff,stroke:#9B1F33
    style SG fill:#DD3522,color:#fff,stroke:#9B1F1A
    style EC2 fill:#FF9900,color:#111,stroke:#B36B00
    style ALB fill:#8C4FFF,color:#fff,stroke:#5A2DB8
    style AUTO fill:#E7157B,color:#fff,stroke:#A10F56
```

> [!TIP]
> Los stacks se comunican con **exports** (`ExamenCC-*`). Cada uno publica sus valores en `Outputs` y los demás los leen con `!ImportValue`. Por eso el orden de despliegue importa.

---

## 🔀 Flujo de trabajo (GitFlow)

```mermaid
gitGraph
    commit id: "estructura base"
    branch develop
    checkout develop
    branch feature/s3
    commit id: "stack S3"
    checkout develop
    merge feature/s3 id: "PR aprobado por Jesús"
    branch feature/ec2
    commit id: "stack EC2 + web"
    checkout develop
    merge feature/ec2
    branch feature/alb-asg
    commit id: "stack ALB-ASG"
    checkout develop
    merge feature/alb-asg id: "PR aprobado por Leonardo"
    checkout main
    merge develop id: "release → deploy 🚀"
```

| Regla del repositorio | ✅ |
|:---|:---:|
| `main` y `develop` protegidas contra cambios directos | ✅ |
| Todo cambio entra por **Pull Request** | ✅ |
| **1 aprobación** obligatoria del otro integrante | ✅ |
| El autor **no puede** aprobar su propio PR | ✅ |
| Las aprobaciones deben ser sobre la **versión más reciente** | ✅ |
| El despliegue a AWS **solo** se hace desde `main` (environment `aws-prod`) | ✅ |

---

## ⚙️ Workflows

```mermaid
sequenceDiagram
    autonumber
    actor Dev as 👩‍💻 Integrante
    participant GH as GitHub
    participant GA as GitHub Actions
    participant CF as CloudFormation
    participant AWS as AWS

    Dev->>GH: Pull Request develop → main
    GH-->>Dev: ✅ Aprobado por el otro integrante
    Dev->>GH: Merge a main
    GH->>GA: dispara deploy.yml
    GA->>CF: S3 → IAM → Security → EC2 → ALB-ASG → Automation
    CF->>AWS: crea los recursos
    AWS-->>Dev: 🌐 Web disponible (Elastic IP y DNS del ALB)
```

<table>
<tr>
<td width="50%" valign="top">

### 🚀 `deploy.yml`
- Se ejecuta con cada **push a `main`**.
- Un solo job, **Deploy**, con un step por stack.
- Sube la web a S3 como `app/app.zip`.
- Usa el environment **`aws-prod`**, restringido a `main`.

</td>
<td width="50%" valign="top">

### 🧹 `destroy.yml`
- Se ejecuta **manualmente** (`workflow_dispatch`) y pide escribir `DESTROY` para confirmar.
- Un solo job, **Destroy**.
- Vacía el bucket y borra los 6 stacks en **orden inverso**.
- Deja la cuenta de AWS limpia y sin costos.

</td>
</tr>
</table>

---

## 📁 Estructura del repositorio

```text
examen-final-cloud/
├── 📂 .github/
│   └── 📂 workflows/
│       ├── 🚀 deploy.yml        # crea los 6 stacks en orden (solo main)
│       └── 🧹 destroy.yml       # borra los 6 stacks en orden inverso
├── 📂 templates/
│   ├── 🪣 s3.yml
│   ├── 🔐 iam.yml
│   ├── 🛡️ security.yml
│   ├── 🖥️ ec2.yml
│   ├── ⚖️ alb-asg.yml
│   └── ⏰ automation.yml
├── 📂 web/
│   └── 🌐 index.html            # se sube a S3 como app/app.zip
└── 📄 README.md
```

---

## ⏰ Escalado programado

| Acción | Horario (lun–vie, UTC) | Capacidad deseada |
|:---|:---:|:---:|
| 📈 Incremento mañana | 07:00 | **3** |
| 📈 Incremento mediodía | 12:00 | **4** |
| 📉 Reducción tarde | 15:00 | **3** |
| 📉 Reducción noche | 19:00 | **2** |

---

## ▶️ Cómo usarlo

<details>
<summary><b>1. Configurar el repositorio</b></summary>

- Crear el environment **`aws-prod`** con la regla de rama `main`.
- Agregar los secretos `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` y `AWS_REGION`.

</details>

<details>
<summary><b>2. Desplegar</b></summary>

```bash
git checkout -b feature/mi-cambio
git commit -m "feat: mi cambio"
git push -u origin feature/mi-cambio
# PR → develop (aprobado) → PR → main (aprobado) → 🚀 deploy automático
```

</details>

<details>
<summary><b>3. Destruir todo</b></summary>

**Actions → Destroy → Run workflow → main** y escribe `DESTROY` para confirmar.

</details>

> [!WARNING]
> El ALB, las instancias EC2 y la Elastic IP generan costo por hora. Ejecuta **Destroy** cuando termines.

---

<div align="center">

**Hecho con ☁️ y ☕ por Leonardo Geney y Jesús Ojeda**

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:FFB84D,50:FF9900,100:232F3E&height=120&section=footer" width="100%"/>

</div>
