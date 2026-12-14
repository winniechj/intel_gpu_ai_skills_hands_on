<!DOCTYPE html>
<html lang="zh-Hant">

<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Intel GPU AI Skills Hands-on Workshop</title>

<style>
:root {
    --blue: #0071c5;
    --dark: #003c71;
    --cyan: #00a5cf;
    --background: #f3f6fb;
    --text: #253247;
    --border: #dce5ee;
}

* {
    box-sizing: border-box;
}

html {
    scroll-behavior: smooth;
}

body {
    margin: 0;
    background: var(--background);
    color: var(--text);
    font-family: Arial, "Microsoft JhengHei", sans-serif;
    line-height: 1.7;
}

header {
    background: linear-gradient(120deg, #003c71, #0071c5);
    color: white;
    padding: 55px 8%;
}

header h1 {
    font-size: 40px;
    margin: 10px 0;
}

header p {
    color: #e4f3ff;
    font-size: 17px;
}

.container {
    max-width: 1100px;
    margin: auto;
    padding: 25px;
}

.card {
    background: white;
    border-radius: 14px;
    padding: 28px;
    margin-bottom: 25px;
    box-shadow: 0 4px 18px rgba(0,0,0,.06);
}

h2 {
    color: var(--dark);
    border-bottom: 2px solid var(--border);
    padding-bottom: 12px;
}

h3 {
    color: var(--blue);
    margin-top: 25px;
}

.badge {
    display: inline-block;
    padding: 5px 12px;
    border-radius: 20px;
    background: #e1f2ff;
    color: #00599d;
    font-weight: bold;
    font-size: 13px;
}

.terminal-label {
    display: inline-block;
    background: #dcefff;
    color: #00599d;
    padding: 4px 12px;
    border-radius: 6px;
    font-size: 13px;
    font-weight: bold;
    margin: 8px 0;
}

.terminal {
    background: #101d30;
    color: #e8f3ff;
    padding: 18px;
    border-radius: 10px;
    margin: 12px 0;
    overflow-x: auto;
    white-space: pre-wrap;
    overflow-wrap: anywhere;
    font-family: Consolas, monospace;
    font-size: 14px;
    line-height: 1.55;
}

button {
    background: var(--blue);
    color: white;
    border: none;
    border-radius: 7px;
    padding: 8px 15px;
    cursor: pointer;
    margin: 8px 0;
}

button:hover {
    background: var(--dark);
}

button:focus-visible,
select:focus-visible,
a:focus-visible {
    outline: 3px solid orange;
    outline-offset: 2px;
}

.note {
    background: #e8f5ff;
    border-left: 5px solid var(--blue);
    padding: 15px;
    margin: 15px 0;
    border-radius: 5px;
}

.warning {
    background: #fff4df;
    border-left: 5px solid #e5a000;
    padding: 15px;
    margin: 15px 0;
    border-radius: 5px;
}

.success {
    background: #e6f8ed;
    border-left: 5px solid #15965a;
    padding: 15px;
    margin: 15px 0;
    border-radius: 5px;
}

.step {
    border: 1px solid var(--border);
    padding: 18px;
    border-radius: 10px;
    margin-top: 18px;
}

.grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 15px;
}

.grid-item {
    background: #edf6ff;
    padding: 18px;
    border-radius: 10px;
}

select {
    font-size: 16px;
    padding: 10px;
    border: 1px solid var(--border);
    border-radius: 8px;
}

nav {
    display: flex;
    gap: 8px;
    flex-wrap: wrap;
    margin-bottom: 25px;
}

nav a {
    background: white;
    border: 1px solid var(--border);
    padding: 8px 14px;
    border-radius: 20px;
    color: var(--blue);
    text-decoration: none;
    font-size: 14px;
}

.checklist label {
    display: block;
    padding: 8px;
}

footer {
    text-align: center;
    padding: 30px;
    color: #68788c;
    font-size: 13px;
}

@media(max-width:600px) {
    header h1 {
        font-size: 28px;
    }

    .card {
        padding: 18px;
    }

    .grid {
        grid-template-columns: 1fr;
    }
}
</style>
</head>

<body>

<header>
    <span class="badge">INTEL GPU HANDS-ON WORKSHOP</span>

    <h1>Intel GPU AI Skills</h1>

    <p>
        From Model Deployment to
        Inference Benchmarking and VTune Profiling
    </p>

    <p>
        Intel Arc Pro B70 | Ubuntu 24.04 |
        Docker | vLLM | OpenCode
    </p>
</header>

<div class="container">

<!-- WELCOME -->

<div class="card">

<h2>Welcome to the Workshop!</h2>

<p>
本次實作將使用 Intel Arc Pro B70 GPU，
學習 AI Inference Deployment、Benchmarking
以及 Performance Profiling。
</p>

<h3>請選擇你的組別</h3>

<select id="groupSelect" onchange="updateGroup()">
    <option value="1">Group 1</option>
    <option value="2">Group 2</option>
    <option value="3">Group 3</option>
    <option value="4">Group 4</option>
</select>

<div class="note">
    <strong>Your Environment</strong>
    <p id="groupInfo"></p>
</div>

<h3>Learning Objectives</h3>

<ol>
    <li>Understand Intel GPU Docker Deployment</li>
    <li>Discover Intel GPU Hardware</li>
    <li>Verify vLLM Inference Server</li>
    <li>Install Intel GPU AI Skills</li>
    <li>Configure OpenCode AI Agent</li>
    <li>Evaluate Model Compatibility</li>
    <li>Deploy AI Models</li>
    <li>Benchmark AI Inference</li>
    <li>Analyze Bottlenecks with Intel VTune</li>
</ol>



<div class="warning">
    <strong>Important</strong>
    <p>
        Docker Containers 與 vLLM Server
        已由講師預先部署完成。
    </p>
    <p>
        本教材完整保留部署指令供學生學習，
        但請勿重複建立已存在的 Container。
    </p>
</div>

<h3>Testing Environment</h3>

<img src="env_arch.png">

</div>


<!-- NAVIGATION -->

<nav>
    <a href="#lab1">Lab 1 Docker</a>
    <a href="#lab2">Lab 2 Student Container</a>
    <a href="#lab3">Lab 3 GPU Discovery</a>
    <a href="#lab4">Lab 4 vLLM API</a>
    <a href="#lab5">Lab 5 OpenCode Setup</a>
    <a href="#lab6">Lab 6 GPU AI Skills</a>
    <a href="#lab7">Lab 7 OpenCode</a>
    <a href="#challenge">Challenges</a>
    <a href="#vtune">VTune Profiling</a>
</nav>


<!-- LAB 1 -->

<div class="card" id="lab1">

<span class="badge">LAB 01</span>

<h2>Understanding Intel GPU Docker Deployment</h2>

<p>
首先了解如何使用 Docker 建立
Intel GPU AI Inference 環境。
</p>

<div class="grid">

<div class="grid-item">
    <h3>vLLM Container</h3>
    <p>
        使用 Intel GPU 執行 AI Model，
        並提供 OpenAI-compatible API。
    </p>
</div>

<div class="grid-item">
    <h3>Student Container</h3>
    <p>
        提供 Linux Terminal、OpenCode
        與 Intel GPU AI Skills。
    </p>
</div>

</div>

<div class="note">
    <strong>Architecture</strong>
    <p>
        Student Container → Docker Network →
        vLLM Server → Intel Arc Pro B70
    </p>
</div>

<h3>Step 1. Pull vLLM XPU Image</h3>

<span class="terminal-label">Host Terminal</span>

(已完成不須執行)

<pre class="terminal" id="pull">docker pull vllm/vllm-openai-xpu:latest</pre>

<p>
這個指令會下載支援 Intel XPU 的 vLLM Image。
正式部署建議使用已驗證的 Image Tag。
</p>


<h3>Step 2. Create vLLM Container</h3>

<span class="terminal-label">Host Terminal</span>



<pre class="terminal" id="vllmDocker"></pre>

<h3>Docker Parameters</h3>

<ul>
    <li><strong>--device：</strong>提供 GPU Render Node。</li>
    <li><strong>--group-add：</strong>設定 GPU 存取群組。</li>
    <li><strong>--network：</strong>指定 Docker Network。</li>
    <li><strong>--shm-size：</strong>設定 Shared Memory。</li>
    <li><strong>-v：</strong>掛載 Model Cache。</li>
    <li><strong>--entrypoint：</strong>先進入 Bash。</li>
</ul>

<div class="warning">
    GPU Render Node 必須由講師確認與實體 GPU 的對應。
</div>

<h3>Step 3. Start vLLM Server</h3>

<span class="terminal-label">Inside vLLM Container</span>

<pre class="terminal" id="serve">vllm serve Qwen/Qwen3.5-9B   --port 8000   --tensor-parallel-size 1   --max-model-len 32768   --max-num-seqs 16   --gpu-memory-utilization 0.80   --enable-auto-tool-choice   --tool-call-parser qwen3_xml   --reasoning-parser qwen3   --enforce-eager   --profiler-config '{"profiler":"torch","torch_profiler_dir":"/tmp/vllm_profiles"}'</pre>
<h3>Understanding vLLM Parameters</h3>

<ul>
  <li>
    <strong>Model (Qwen/Qwen3.5-9B)</strong>
    指定要載入的 AI 模型。
  </li>
  <li>
    <strong>--port 8000</strong>
    設定 vLLM API Server 的連接埠。
  </li>
  <li>
    <strong>--tensor-parallel-size 1</strong>
    使用單張 GPU 執行模型。
  </li>
  <li>
    <strong>--max-model-len 32768</strong>
    設定最大 Context Length 為 32768 Tokens。
  </li>
  <li>
    <strong>--max-num-seqs 16</strong>
    設定同時處理的最大 Sequence 數量為 16。
  </li>
  <li>
    <strong>--gpu-memory-utilization 0.80</strong>
    設定 vLLM 的 GPU 記憶體預算為 80%。
  </li>
  <li>
    <strong>--enable-auto-tool-choice</strong>
    啟用 Automatic Tool Calling，讓模型自行決定是否呼叫工具。
  </li>
  <li>
    <strong>--tool-call-parser qwen3_xml</strong>
    使用 Qwen3 XML Parser，將模型輸出解析為結構化 Tool Calls。
  </li>
  <li>
    <strong>--reasoning-parser qwen3</strong>
    解析模型的 Reasoning Content，區分思考過程與最終回答。
  </li>
  <li>
    <strong>--enforce-eager</strong>
    使用 Eager Execution，停用 CUDA Graph，方便除錯與 Profiling。
  </li>
  <li>
    <strong>--profiler-config</strong>
    啟用 PyTorch Profiler，將 Profiling 結果儲存至
    /tmp/vllm_profiles，用於分析 GPU Inference 效能。
  </li>
</ul>

<div class="warning">
    Tool Calling 需要模型、Parser、Chat Template
    與 vLLM 版本相容。
    模型能聊天不代表一定能執行 Agent Tools。
</div>

<div class="success">
    <strong>Expected Result</strong>
    <p>
        vLLM 成功載入模型並提供 API。
        請保持 Server 運行。
    </p>
</div>

</div>


<!-- LAB 2 -->

<div class="card" id="lab2">

<span class="badge">LAB 02</span>

<h2>Student Docker Environment</h2>


<h3>Step 1. Create Student Container</h3>

開啟另一個terminal <br>

<span class="terminal-label">Host Terminal</span>


<pre class="terminal" id="studentDocker"></pre>

<h3>Resource Allocation</h3>

<ul>
    <li><strong>--cpus=8：</strong>CPU 使用配額。</li>
    <li><strong>--memory=24g：</strong>RAM 上限。</li>
    <li><strong>--shm-size=4g：</strong>Shared Memory。</li>
    <li><strong>-dit：</strong>背景執行。</li>
    <li><strong>sleep infinity：</strong>保持 Container 運作。</li>
</ul>

<div class="note">
    基礎 Ubuntu Image 不會自動包含 OpenCode、
    Node.js、xpu-smi 或 Intel GPU Runtime。
    這些工具需要由講師事先準備。
</div>

</div>


<!-- LAB 3 -->

<div class="card" id="lab3">

<span class="badge">LAB 03</span>

<h2>Discover Your Intel GPU</h2>

<h3>Step 1. GPU Management Interface </h3>

<span class="terminal-label">Student Container</span>


<pre class="terminal" id="gpuDiscovery">
apt update
apt install -y software-properties-common
add-apt-repository -y ppa:kobuk-team/intel-graphics
apt update
apt install -y xpu-smi intel-opencl-icd libze1 libze-intel-gpu1
xpu-smi</pre>

<p>
確認 GPU Model、Device 與 Driver 資訊。
</p>


<h3>Step 2. GPU Monitoring</h3>


<pre class="terminal" id="gpuStats">xpu-smi stats -d 0</pre>

<p>觀察：</p>

<ul>
    <li>GPU Utilization</li>
    <li>GPU Memory Usage</li>
    <li>GPU Power（若支援）</li>
    <li>GPU Temperature（若支援）</li>
</ul>

<div class="note">
    <strong>Think About It</strong>
    <p>
        為什麼 GPU Memory Usage 很高，
        GPU Utilization 卻可能很低？
    </p>
    <p>
        提示：模型權重可能已經載入 GPU，
        但 GPU 不一定正在執行推論。
    </p>
</div>

<div class="warning">
    如果 xpu-smi 無法使用，
    請通知講師，不要自行修改 Host Driver。
</div>

</div>


<!-- LAB 4 -->

<div class="card" id="lab4">

<span class="badge">LAB 04</span>

<h2>Verify vLLM Inference Server</h2>

<h3>Step 1. Check Available Models</h3>

<span class="terminal-label">Student Container</span>
<br>
安裝 curl package
<pre class="terminal">apt install curl</pre>

<br>
測試可否 call 到 vllm server
<pre class="terminal" id="curlModel"></pre>

<div class="success">
    <strong>Expected Result</strong>
    <p>
        API 回傳 JSON 格式的模型資訊，
        包含 Model ID。
    </p>
</div>


<h3>Step 2. Test AI Inference</h3>


<pre class="terminal" id="curlChat"></pre>

<p>
確認 API 回傳 choices 與模型生成內容。
</p>

<div class="warning">
    如果出現 Could not resolve host，
    請確認 Student Container 與 vLLM Container
    位於相同的 Docker Network。
</div>

</div>


<!-- LAB 5 -->

<div class="card" id="lab5">

<span class="badge">LAB 05</span>

<h2>OpenCode Installation & Configuration</h2>

<p>
OpenCode 是本次課程使用的 AI Coding Agent。
</p>

<div class="warning">
    以下安裝與設定步驟已由講師準備。
    學生主要閱讀理解，不需要覆蓋既有設定。
</div>


<h3>Step 1. Install OpenCode</h3>


<pre class="terminal" id="installOpenCode">curl -fsSL https://opencode.ai/v2/install | bash
source ~/.bashrc
</pre>



<h3>Step 2. Verify OpenCode</h3>

<pre class="terminal" id="verifyOpenCode">opencode --version</pre>


<h3>Step 3. Configure OpenCode</h3>

<p>
OpenCode 透過 OpenAI-compatible Provider
連接同組的 vLLM Server。
</p>



<pre class="terminal" id="configSetup">mkdir -p ~/.config/opencode
apt install vim
vim ~/.config/opencode/opencode.json</pre>

<p>
    編輯前請先備份現有設定，
    不要直接覆蓋。
</p>

<h3>OpenCode Config Example</h3>
按 " i " 進入 insert 模式

<pre class="terminal" id="configOpenCode"></pre>
按 " esc -> :wq "  儲存檔案並退出
</div>


<!-- LAB 6 -->

<div class="card" id="lab6">

<span class="badge">LAB 06</span>

<h2>Install Intel GPU AI Skills</h2>

<p>
Intel GPU AI Skills 提供標準化的 GPU
環境檢查、模型部署、Benchmarking
與 Profiling 工作流程。
</p>

<div class="note">
    <strong>What is an Agent Skill?</strong>
    <p>
        Agent Skill 不是 AI Model，也不是 GPU Runtime。
    </p>
    <p>
        它是一組任務指引，讓 Agent 知道如何使用
        工具完成特定工作。
    </p>
</div>


<h3>Step 1. Check Prerequisites</h3>


<pre class="terminal" id="prerequisites">
apt install git
git --version</pre>


<h3>Step 2. Clone Intel GPU AI Skills</h3>

<p>
    本次課程使用：
    <a href="https://github.com/intel/gpu-ai-skills"
       target="_blank"
       rel="noopener noreferrer">
       Intel GPU AI Skills GitHub
    </a>
</p>


<pre class="terminal" id="cloneSkills">cd /workspace

git clone https://github.com/intel/gpu-ai-skills.git

cd gpu-ai-skills</pre>


<h3>Step 3. Install Skills for OpenCode</h3>


<pre class="terminal" id="installSkills">bash scripts/install.sh --agent opencode</pre>

<div class="warning">
    請先閱讀安裝腳本及其支援的參數。
    如果目前版本不支援 --agent opencode，
    請依 Repository 的安裝說明操作。

    如果已安裝相同名稱的 Skills，
    請先確認版本，避免重複安裝。
</div>


<h3>GPU AI Skills</h3>

<div class="grid">

<div class="grid-item">
    <h3>Setup </h3>
    <ul>
        <li>xpu-system-setup</li>
        <li>xpu-discover</li>
        <li>xpu-runtime-preflight</li>
        <li>xpu-container-run</li>
    </ul>
</div>

<div class="grid-item">
    <h3>Model Planning</h3>
    <ul>
        <li>model-can-it-fit</li>
        <li>model-config-recommend</li>
        <li>xpu-deploy-plan</li>
    </ul>
</div>

<div class="grid-item">
    <h3>Deployment</h3>
    <ul>
        <li>xpu-model-type-detect</li>
        <li>torch-xpu-run</li>
        <li>vllm-xpu-run</li>
        <li>vllm-omni-xpu-run</li>
        <li>sglang-xpu-run</li>
        <li>sglang-diffusion-xpu-run</li>
        <li>llamacpp-xpu-run</li>
    </ul>
</div>

<div class="grid-item">
    <h3>Benchmark </h3>
    <ul>
        <li>torch-xpu-benchh</li>
        <li>vllm-xpu-bench</li>
        <li>sglang-xpu-bench</li>
    </ul>
</div>

<div class="grid-item">
    <h3>Profile</h3>
    <ul>
        <li>torch-xpu-profile</li>
        <li>vllm-xpu-profile</li>
        <li>xpu-profile-unitrace</li>
        <li>vtune-xpu-offload</li>
        <li>vtune-gpu-hotspots</li>
        <li>vtune-vllm</li>
        <li>enable-full-system-monitoring</li>
    </ul>
</div>

<div class="grid-item">
    <h3>Migrate </h3>
    <ul>
        <li>cuda-to-xpu-migration</li>
        <li>xpu-port</li>
    </ul>
</div>

</div>

</div>


<!-- LAB 7 -->

<div class="card" id="lab7">

<span class="badge">LAB 07</span>

<h2>Start OpenCode AI Agent</h2>

<h3>Step 1. Launch OpenCode</h3>


<pre class="terminal" id="launchOpenCode">
opencode</pre>


<h3>Step 2. Select Local Model</h3>

<p>
    在 OpenCode 中輸入：
</p>

<pre class="terminal">/models</pre>

<p>
    選擇：
</p>

<strong>Qwen3.5-9B on Intel B70</strong>

<p>
    實際名稱以 OpenCode 模型清單顯示為準。
</p>


<h3>Step 3. Verify Tool Calling</h3>

<p>
    先確認 Agent 能真正執行工具。
</p>

輸入以下 Prompt:
<pre class="terminal" id="toolPrompt">使用 GPU AI Skills 偵測我目前系統上的GPU</pre>
(約1分鐘)
<div class="success">
    <strong>Expected Result</strong>
    <p>
        OpenCode 應顯示實際 Shell Tool Call，
        並回傳工作結果。
    </p>
</div>

<div class="warning">
    如果 OpenCode 只輸出文字、Thinking，
    或完全沒有結果，
    請通知講師檢查 Tool Calling。
    不要把文字建議視為真正的工具執行。
</div>

</div>


<!-- CHALLENGES -->

<div class="card" id="challenge">

<span class="badge">HANDS-ON CHALLENGE</span>

<h2>Intel GPU AI Skills 測試場景</h2>


<p>
    接下來透過四個挑戰，
    體驗完整的 AI Inference Lifecycle。
</p>

<div class="note">
    <strong>Workflow</strong>
    <p>
        Assess → Deploy → Benchmark → Profile
    </p>
</div>

<!-- CHALLENGE 1 -->

<h3>Scenario 1. 評估模型是否能在現有環境執行</h3>

<p>
    確認 Model + Skills 是否能在目前的
    Intel GPU 環境執行。
</p>
(約2分鐘)

<pre class="terminal" id="prompt1">請使用 GPU AI Skills 評估 openai/gpt-oss-20b 可以跑在目前環境&硬體上嗎? 不要幫我安裝任何軟體。</pre>


<!-- CHALLENGE 2 -->

<h3>Scenario 2. 部署模型, 以 GPT-OSS-20B 為例</h3>

<p>
    了解模型部署、量化格式、
    GPU Memory 與 Runtime Compatibility。
</p>


<pre class="terminal" id="prompt2">請使用 GPU AI Skills 告訴我如何部署 vllm gpt-oss-20b model, 用我可以跑的 data type 在我目前的 GPU 環境上，不要幫我安裝任何軟體</pre>
(約1-3分鐘)

<!-- CHALLENGE 3 -->

<h3>Scenario 3. 進行 Benchmark 評測</h3>

<p>
    測試模型在 Intel GPU 上的推論效能。
</p>


<pre class="terminal" id="prompt3"></pre>
(約2分鐘)
<div class="note">
    <strong>Inference Metrics</strong>
    <ul>
        <li><strong>TTFT：</strong>Time to First Token</li>
        <li><strong>TPOT：</strong>Time per Output Token</li>
        <li><strong>Throughput：</strong>Requests/s 或 Tokens/s</li>
        <li><strong>Concurrency：</strong>同時處理的請求數</li>
        <li><strong>Latency：</strong>完成請求的時間</li>
    </ul>
</div>

<div class="warning">
    2048 Input + 2048 Output 至少需要約
    4096 Tokens 的 Context Budget，
    並預留特殊 Token 與其他開銷。

    Benchmark 前必須確認模型與 Runtime
    支援該 Context Length。
</div>


<!-- CHALLENGE 4 -->

<div id="vtune">

<h3>Scenario 4. 分析效能及瓶頸</h3>

<p>
    使用分析工具查找 AI Inference Workload 的效能瓶頸，提升效能。
</p>

(1) 先進行 Profile
<pre class="terminal" id="prompt4"></pre>
(2) 搬移 Profile Data (從 vllm container 搬移到 opencode 所在之 container)
<br>
開啟另一視窗: <pre class="terminal">ctrl+b+%</pre>
<pre class="terminal">
mkdir -p /tmp/vllm_trace_transfer
docker cp vllm-1:/tmp/vllm_profiles/. /tmp/vllm_trace_transfer/
docker exec group-1 mkdir -p /tmp/vllm_profiles
docker cp /tmp/vllm_trace_transfer/. group-1:/tmp/vllm_profiles/
</pre>
(3) 分析 Profile Data

<pre class="terminal" id="prompt5"></pre>

<div class="note">
    <strong>Learning Objectives</strong>

    <ul>
        <li>GPU Kernel Hotspots</li>
        <li>CPU/GPU Execution Timeline</li>
        <li>GPU Busy Time</li>
        <li>Compute vs. Memory Bottlenecks</li>
        <li>Performance Optimization</li>
    </ul>
</div>

<div class="warning">
    OpenCode 與 vLLM 位於不同 Container。

    Student Container 不一定能直接存取
    vLLM Process 或 VTune Profiling 權限。

    請勿使用 --privileged 或掛載 Host Docker Socket
    來繞過教學環境的權限限制。

    Profiling 必須由講師核准。
</div>

</div>

</div>





<!-- COMPLETION CHECKLIST -->

<div class="card">

<h2>Workshop Completion Checklist</h2>

<div class="checklist">

<label>
<input type="checkbox">
我了解 Intel GPU Docker Deployment
</label>

<label>
<input type="checkbox">
我成功進入自己的 Student Container
</label>

<label>
<input type="checkbox">
我完成 GPU Discovery
</label>

<label>
<input type="checkbox">
我成功呼叫 vLLM API
</label>

<label>
<input type="checkbox">
我確認 Intel GPU AI Skills 安裝結果
</label>

<label>
<input type="checkbox">
我成功啟動 OpenCode
</label>

<label>
<input type="checkbox">
我確認 Agent 可以實際呼叫工具
</label>

<label>
<input type="checkbox">
我完成 Model Compatibility Assessment
</label>

<label>
<input type="checkbox">
我了解 Model Deployment Workflow
</label>

<label>
<input type="checkbox">
我取得 Benchmark 結果或確認執行限制
</label>

<label>
<input type="checkbox">
我取得 VTune Profiling 結果或確認執行限制
</label>

</div>

<div class="success">

<h3>Key Takeaway</h3>

<p>
Intel GPU AI Deployment 不只是執行模型，
還包含：
</p>

<ul>
    <li>Hardware Discovery</li>
    <li>Runtime Validation</li>
    <li>Model Memory Planning</li>
    <li>Model Deployment</li>
    <li>Inference Benchmarking</li>
    <li>VTune Profiling</li>
    <li>Performance Optimization</li>
</ul>

<p>
Intel GPU AI Skills 可以協助 AI Agent
依照標準化流程完成這些工作。
</p>

</div>

</div>

</div>


<footer>

Intel GPU AI Hands-on Workshop

<br>

Intel Arc Pro B70 Training Environment

<br><br>

本次 B70 實驗結果不代表
Intel D270 / Crescent Island 的實測效能或相容性。

<br><br>

Reference:
<a href="https://github.com/intel/gpu-ai-skills"
   target="_blank"
   rel="noopener noreferrer">
Intel GPU AI Skills GitHub
</a>

</footer>


<script>

const configurations = {

    1: {
        gpu: "renderD128",
        port: 8001,
        jupyter: 8881
    },

    2: {
        gpu: "renderD129",
        port: 8002,
        jupyter: 8882
    },

    3: {
        gpu: "renderD130",
        port: 8003,
        jupyter: 8883
    },

    4: {
        gpu: "renderD131",
        port: 8004,
        jupyter: 8884
    }

};


function setCommand(id, text) {

    const element = document.getElementById(id);

    if (element) {
        element.textContent = text;
    }

}


function updateGroup() {

    const group =
        document.getElementById("groupSelect").value;

    const config = configurations[group];

    const gpu = config.gpu;

    const port = config.port;

    const jupyter = config.jupyter;

    const network = `group${group}-net`;

    const vllm = `vllm-${group}`;

    const student = `group-${group}`;


    document.getElementById("groupInfo").textContent =
        `Group ${group} | GPU: ${gpu} | ` +
        `vLLM: ${vllm} | Student: ${student} | ` +
        `Network: ${network}`;


    // vLLM Docker

    setCommand("vllmDocker",
`docker run -it \\
  --name ${vllm} \\
  --network ${network} \\
  --device=/dev/dri/${gpu} \\
  --group-add="$(stat -c '%g' /dev/dri/${gpu})" \\
  --shm-size=8g \\
  -p 127.0.0.1:${port}:8000 \\
  -v "$HOME/b70-workshop/hf-cache:/root/.cache/huggingface" \\
  -e VLLM_WORKER_MULTIPROC_METHOD=spawn \\
  --entrypoint /bin/bash \\
  vllm/vllm-openai-xpu:latest`);


    // Enter vLLM

    setCommand(
        "enterVllm",
        `docker exec -it ${vllm} bash`
    );


    // Student Docker

    setCommand("studentDocker",
`docker run -it \\
  --name ${student} \\
  --hostname ${student} \\
  --network ${network} \\
  --device=/dev/dri/${gpu} \\
  --group-add="$(stat -c '%g' /dev/dri/${gpu})" \\
  --cpus=8 \\
  --memory=24g \\
  --shm-size=4g \\
  -p 127.0.0.1:${jupyter}:8888 \\
  -v "$HOME/b70-workshop/group${group}:/workspace" \\
  -w /workspace \\
  ubuntu:24.04 \\
  /bin/bash`);


    // Enter Student Container

    setCommand(
        "enterStudent",
        `docker exec -it ${student} bash`
    );


    // vLLM Models API

    setCommand(
        "curlModel",
        `curl http://${vllm}:8000/v1/models`
    );

    // PROMPT 3

    setCommand(
        "prompt3",
        `請使用 curl 對 http://${vllm}:8000/v1 進行快速 Benchmark。 模型：Qwen/Qwen3.5-9B，Concurrency：5，Output：最多 64 tokens。請實際執行，告訴我TTFT, TPOT等數據。不要安裝任何套件或修改 Server。回報實測結果，不要估算。`
    );

    


    // PROMPT 4

    setCommand(
        "prompt4",
        `請使用 vllm-xpu-profile skill。

Server: http://${vllm}:8000
Model: Qwen/Qwen3.5-9B

Profiler 已啟用：
--profiler-config '{"profiler":"torch","torch_profiler_dir":"/tmp/vllm_profiles"}'
注意：
OpenCode 與 vLLM 位於不同 Container。
Trace 不在 OpenCode 本地檔案系統。

請執行以下流程：

1. curl POST /start_profile
2. 發送一次簡短的 chat/completions 推論
   - max_tokens: 32
   - stream: false
3. curl POST /stop_profile
4. 顯示 Profiling 結果儲存位置
5. 簡單總結結果

限制：
- 不重新啟動 vLLM
- 不執行 vllm bench
- 不進行多輪 Benchmark
- 不重試失敗的操作
- 每個 curl 最多等待 30 秒
- 若 start 成功，必須嘗試 stop
- 不進行完整 Trace 分析`
    );

    
// PROMPT 5

    setCommand(
        "prompt5",
        `請使用 Intel GPU AI Skills 分析已完成的
vLLM XPU Profiling Trace。
Trace Directory: /tmp/vllm_profiles
請執行：

1. 找出最新的 Torch Profiler Trace
2. 確認 Trace 格式及 CPU/XPU Events
3. 分析耗時最高的 5 個 Operations
4. 檢查 GPU Idle Gaps
5. 找出可能的 Performance Bottlenecks
6. 提供 3 個優化建議`
    );


    // vLLM Chat API

    setCommand("curlChat",
`curl http://${vllm}:8000/v1/chat/completions \\
  -H "Content-Type: application/json" \\
  -d '{
    "model": "Qwen/Qwen3.5-9B",
    "messages": [
      {
        "role": "user",
        "content": "Hello! Introduce yourself."
      }
    ],
    "max_tokens": 128
  }'`);


    // OpenCode Configuration

    const opencodeConfig = {

        "$schema": "https://opencode.ai/config.json",

        "providers": {

            "vllm": {

                "name": "Intel B70 Local vLLM",

                "package":
                    "@opencode/ai/providers/openai-compatible",

                "settings": {

                    "baseURL":
                        `http://vllm-${group}:8000/v1`

                },

                "models": {

                    "Qwen3.5-9B": {

                        "name":
                            "Qwen3.5-9B on Intel B70"

                    }

                }

            }

        },

        "model": "vllm/Qwen/Qwen3.5-9B",

        "permission": {

            "skill": {

                "*": "allow"

            }

        }

    };


    setCommand(
        "configOpenCode",
        JSON.stringify(opencodeConfig, null, 2)
    );

}


// Copy Command

async function copyCommand(id) {

    const element = document.getElementById(id);

    if (!element) {
        alert("Command not found.");
        return;
    }

    const text = element.textContent;

    try {

        await navigator.clipboard.writeText(text);

        alert("Copied successfully!");

    } catch (error) {

        const textarea =
            document.createElement("textarea");

        textarea.value = text;

        textarea.style.position = "absolute";
        textarea.style.left = "-9999px";

        document.body.appendChild(textarea);

        textarea.select();

        const success =
            document.execCommand("copy");

        document.body.removeChild(textarea);

        if (success) {
            alert("Copied successfully!");
        } else {
            alert("Please select and copy manually.");
        }

    }

}


// Initialize

updateGroup();

</script>

</body>
</html>
