# r0re

> [!CAUTION]
> **法律免责声明 & 使用合规须知｜使用前必读**
>
> **本工具用于合法的软件逆向分析、技术学习、学术研究及 CTF 竞赛。使用者须确保分析对象来源合法，并具备相应授权或其他合法依据。严禁用于侵权破解、窃取数据、侵犯隐私及其他违法活动。**
>
> **请在下载、部署或使用前完整阅读下方声明。**

## 法律免责声明 & 使用合规须知

### 1. 工具定位

本项目（以下简称「本工具」）是面向 Android 应用的软件逆向分析与任务编排工具，用于辅助理解程序结构、代码逻辑、算法实现及运行行为。

本工具适用于合法的技术学习、学术研究、CTF 竞赛，以及对自有或已获合法授权软件的分析。分析过程和分析结果的使用均应遵守适用法律法规，尊重软件著作权、商业秘密及个人信息权益。

### 2. 分析对象与授权范围

**使用者应在开始分析前，确认软件、样本、设备及相关数据的来源合法，并具备开展相应分析活动的授权或其他合法依据。**

- 分析自有软件时，应确认涉及的第三方组件、数据及服务也在允许使用的范围内。
- 分析第三方软件时，应核实适用法律、许可协议及授权范围；需要取得许可的，应事先取得权利人的明确授权，并保留书面记录。
- 分析 CTF 或教学样本时，应遵守赛事规则、教学要求和样本许可范围。
- 涉及动态运行或设备交互时，应使用有权操作的设备和环境，不得超出授权范围访问第三方服务或获取数据。

**获得软件副本、能够下载或运行软件，不代表当然获得修改、复制、分发或使用其分析结果的全部权利。**

### 3. 禁止滥用条款

使用者不得利用本工具：

1. 以侵权或其他违法目的破解软件授权、付费限制或技术保护措施，制作、传播盗版软件；
2. 非法获取、披露或使用他人的源代码、商业秘密、账号凭据、个人信息及其他受保护数据；
3. 未经合法授权篡改、植入恶意代码或分发第三方软件，冒用原作者、开发者或产品身份；
4. 将分析结果用于侵犯知识产权、侵犯隐私、欺诈、恶意破坏及其他违法活动；
5. 为他人实施上述行为提供协助。

### 4. 责任边界（核心免责）

1. 项目作者、维护团队及贡献者仅提供公开的技术代码与学术实现，不参与、不知情、不协助任何第三方的非法使用行为，不对第三方使用或滥用本工具产生的任何后果承担刑事、行政、民事责任或连带责任。
2. 使用者应自行判断分析活动及结果使用的合法性，自愿承担使用本工具的全部风险，并对其操作、数据处理、修改和传播行为承担全部责任。任何使用者的违法操作均为其独立行为，与项目作者、维护团队及贡献者无关。
3. 本工具及其自动生成的分析结果按现状提供，不保证结果的准确性、完整性或特定用途适用性。重要结论应经人工核实，运行样本或修改软件前应做好隔离与备份。
4. 因使用、无法使用或依赖本工具及其分析结果造成的任何直接、间接或其他损失，均由使用者自行承担，项目作者、维护团队及贡献者不承担任何责任。

### 5. 使用合规义务

使用者应当：

- 遵守适用的著作权、软件保护、数据安全、个人信息保护及其他相关法律法规，核实许可协议和授权条件；
- 仅处理分析所必需且有权处理的数据，妥善保管样本、日志及分析产物；
- 使用第三方模型或服务时，事先确认有权向该服务提供相关代码、样本内容及数据，不得擅自上传商业秘密、个人信息或其他受限内容；
- 在公开、交付或传播分析结果及修改后的软件前，另行确认相关权利和许可范围；
- 发现分析活动超出合法范围时，立即停止相关操作。

### 6. 违规处置机制

对于已知或有合理依据怀疑涉及违法滥用的请求，项目团队保留拒绝提供技术支持、终止相关协助及依法向有关方面报告的权利。

项目团队可以依法调整项目的维护、分发及支持安排；涉及证据留存或提供时，应遵守适用的数据保护要求。本条不表示本工具会自动监控或收集使用者的分析活动。

### 7. 最终声明

**本工具仅供合法的软件逆向分析与研究使用，严禁侵权及其他违法滥用。任何违法使用行为及其产生的一切后果，由行为人独立承担全部法律责任，与项目开发、维护、贡献团队无关。**

---

English guide: [docs/README.en.md](docs/README.en.md)

中文文档：[docs/README.zh-CN.md](docs/README.zh-CN.md)

`r0re` is a local orchestration service for Android reverse engineering and CTF analysis. It provides a Web UI, keeps project state, and dispatches containerized Android analysis workers powered by Kimi Code.

## Project Lineage

`r0re` started as a secondary development effort based on [oritera/Cairn](https://github.com/oritera/Cairn). Cairn is an AI general-purpose state-space search engine first validated on autonomous penetration testing. Cairn is maintained by [起零衍迹 / oritera](https://github.com/oritera), an open-source organization focused on AI applications and Agent engineering, with security offense and defense as one of its long-term directions.

During `r0re`'s own development, this project also learned from [FishCodeTech/muteki](https://github.com/FishCodeTech/muteki), especially its shared blackboard approach for multi-agent CTF collaboration.

## What You Need

- Docker or Docker Desktop
- Java 17+
- Gradle, or a project-local `./gradlew`
- `curl`
- `python3`
- A Kimi API key

Check your environment:

```bash
./scripts/check-env.sh
```

## Quick Start

```bash
git clone https://github.com/fyrlove/r0re.git
cd r0re
./scripts/setup-dev.sh
```

Edit `.env` and fill your Kimi key:

```env
KIMI_MODEL_API_KEY=your_kimi_key
```

## Model Configuration

During development and testing, `r0re` was used with GPT-5.4, GPT-5.5, GLM-5.1, and Kimi K3. The public repository only keeps the Kimi K3 configuration template.

If you want to use another AI provider or model, clone the project first and ask your local AI coding assistant to add the corresponding dispatch configuration based on `dispatch.kimi.swarm.example.yaml`.

## Worker Count

The number of active workers is configurable in `dispatch.kimi.swarm.yaml`. The default template uses 3 Kimi workers:

```yaml
runtime:
  max_workers: 3
  max_project_workers: 3

workers:
  - name: "kimi_swarm"
    max_running: 3
```

You can set these values to 1, 2, or 3 based on your machine and API quota. The current project has only been tested up to 3 workers.

Start r0re:

```bash
source .env
./start-r0re.sh --no-bridge --config=dispatch.kimi.swarm.yaml
```

Open the Web UI:

```text
http://127.0.0.1:8001
```

## Analyze APKs

Put APK files under:

```text
container-android/test_apk/
```

Then create or resume a project in the Web UI. The dispatcher will start Docker workers according to `dispatch.kimi.swarm.yaml`.

## Example Result

The screenshot below shows a completed Android CTF run based on a Kanxue forum challenge sample:

![r0re Android CTF result](docs/img.png)

Example project input:

```text
Origin:
Analyze the Kanxue Android CTF APK placed under container-android/test_apk/. Recover how the app validates the accepted input across Java, JNI, and native code.

Goal:
Recover the final accepted flag/input and provide a reproducible verification path showing that the Java/native checks accept it.

Hint:
This is an Android reverse-engineering CTF task. Prioritize the Java entry point, JNI bridge, native libraries, runtime-decrypted logic, and anti-debugging checks. Use static analysis first, then confirm candidates with local execution or instrumentation when needed.
```

In this example run, `r0re` completed the project and recovered:

```text
FLAG='kboloy0'
```

## Stop

```bash
./start-r0re.sh --stop --no-bridge --port=8001 --config=dispatch.kimi.swarm.yaml
```

## Local Files

These files are generated locally and should not be committed:

- `.env`
- `dispatch.kimi.swarm.yaml`
- `output/`
- `container-android/test_apk/`

The repository only includes `dispatch.kimi.swarm.example.yaml`. Copying it to `dispatch.kimi.swarm.yaml` is handled by `./scripts/setup-dev.sh`.

## Acknowledgements

`r0re` builds on ideas and engineering experience from these open-source projects:

- [oritera/Cairn](https://github.com/oritera/Cairn): the original foundation for the project and its state-space search / fact-intent orchestration model.
- [FishCodeTech/muteki](https://github.com/FishCodeTech/muteki): inspiration for the shared blackboard mechanism used in multi-agent CTF workflows.
