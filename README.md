![Cryptography Practical Labs](assets/banner.svg)

![2 Labs](https://img.shields.io/badge/2_Labs-0f766e?style=for-the-badge) ![OpenSSL](https://img.shields.io/badge/OpenSSL-0f766e?style=for-the-badge&logo=openssl&logoColor=white) ![Linux](https://img.shields.io/badge/Linux-0f766e?style=for-the-badge&logo=linux&logoColor=white) ![VirtualBox](https://img.shields.io/badge/VirtualBox-0f766e?style=for-the-badge&logo=virtualbox&logoColor=white)

**Contents:** [Overview](#overview) · [Environment and Tools](#environment) · [Lab Index](#labs) · [What I Practiced](#learned) · [Repository Structure](#structure)

<a name="overview"></a>

![Overview](assets/header-overview.svg)

A collection of practical cryptography labs exploring encryption, decryption and cipher modes. The labs use OpenSSL on the SEED Ubuntu virtual machine to encrypt text files and images, and compare how different AES modes behave.

<a name="environment"></a>

![Environment and Tools](assets/header-environment.svg)

All labs were done on the **SEED Ubuntu** virtual machine in **VirtualBox**, using **OpenSSL** and standard Linux commands to inspect file contents, compare file sizes and reconstruct encrypted images.

![OpenSSL](https://img.shields.io/badge/OpenSSL-0f766e?style=flat&logo=openssl&logoColor=white) ![Linux](https://img.shields.io/badge/Linux-0f766e?style=flat&logo=linux&logoColor=white) ![VirtualBox](https://img.shields.io/badge/VirtualBox-0f766e?style=flat&logo=virtualbox&logoColor=white) ![SEED Ubuntu](https://img.shields.io/badge/SEED_Ubuntu-0f766e?style=flat&logo=ubuntu&logoColor=white)

<a name="labs"></a>

![Lab Index](assets/header-labs.svg)

| # | Lab | Focus | Tools |
| --- | --- | --- | --- |
| 00 | [Environment and Tools](labs/Lab_0_Environment.md) | SEED Ubuntu setup and an overview of the tools | VirtualBox, OpenSSL |
| 01 | [AES Encryption Modes Using OpenSSL](labs/Lab_1_AES_Modes.md) | Text encryption, IVs, ECB vs CBC on BMP images, file sizes and padding (CBC vs OFB) | OpenSSL, xxd, head, tail, eog |

<a name="learned"></a>

![What I Practiced](assets/header-learned.svg)

- Encrypting and decrypting text with OpenSSL
- How initialization vectors are used, and which mode does not use one
- Why ECB leaks patterns in images while CBC hides them
- How padding changes file sizes in CBC compared with OFB

<a name="structure"></a>

![Repository Structure](assets/header-structure.svg)

```text
.
├── labs/
│   ├── Lab_0_Environment.md  # Environment and Tools
│   └── Lab_1_AES_Modes.md    # AES Encryption Modes Using OpenSSL
├── assets/                   # README artwork
└── README.md
```

![footer](assets/footer.svg)
