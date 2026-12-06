<div align="center">

# 🛡️ BreakPoint

### Learn to Break. Build to Protect.

**Interactive Web Security Labs — Learn vulnerabilities by experimenting with their fixes.**

[![Live Demo](https://img.shields.io/badge/Live_Demo-Explore_Labs-1A365D?style=for-the-badge&logo=githubpages&logoColor=white)](https://shahd444.github.io/Ghurair/)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)

[Live Demo](https://shahd444.github.io/Ghurair/) · [Security Labs](#-security-labs) · [Getting Started](#-getting-started) · [Architecture](#-architecture) · [Contributors](#-contributors)

</div>

---

## 📖 Overview

**BreakPoint** is a browser-based cybersecurity learning platform that makes common web application vulnerabilities easier to understand through interactive, hands-on experiments.

Instead of simply reading about a vulnerability, learners can select a test payload, observe the behavior of vulnerable code, switch to a secure implementation, and repeat the same experiment to see how the mitigation changes the outcome.

The project bridges the gap between security theory and practical software engineering, with an emphasis on understanding root causes, observing application behavior, and learning secure coding practices.

Built with vanilla HTML, CSS, and JavaScript, BreakPoint runs entirely in the browser. No backend, authentication service, database, or build process is required.

## ✨ Key Features

- **Three interactive security labs** covering access control, concurrency, and JavaScript object integrity.
- **Vulnerable / Fixed modes** for direct comparison of insecure and corrected implementations.
- **Interactive payloads and test scenarios** with simulated responses, execution timelines, or console-style output.
- **Code-level explanations** highlighting vulnerable statements and their corresponding fixes.
- **Real-world context** connecting each vulnerability to documented security incidents and educational references.
- **Reusable lab interface** powered by a shared JavaScript presentation engine.
- **Reset functionality** to repeat experiments from their initial state.
- **Responsive interface** with accessible controls and keyboard-friendly navigation.
- **Static deployment** through GitHub Pages, with no server-side setup.

## 🔬 Security Labs

| Lab | Security concept | Demonstration | OWASP Top 10:2025 mapping* | CWE |
| :--- | :--- | :--- | :--- | :--- |
| 01 — [IDOR](pages/lab-1.html) | Object-level authorization | Access another employee's simulated payroll record | A01 — Broken Access Control | [CWE-639](https://cwe.mitre.org/data/definitions/639.html) |
| 02 — [Race Condition](pages/lab-2.html) | Concurrency and shared state | Redeem a single-use coupon through overlapping requests | A06 — Insecure Design | [CWE-362](https://cwe.mitre.org/data/definitions/362.html) |
| 03 — [Prototype Pollution](pages/lab-3.html) | JavaScript object integrity | Modify inherited properties in an isolated prototype sandbox | A08 — Software or Data Integrity Failures | [CWE-1321](https://cwe.mitre.org/data/definitions/1321.html) |

\* OWASP categories follow the educational mapping used within this project's lab pages; the appropriate classification of a real vulnerability depends on its context.

### 01 — Insecure Direct Object Reference (IDOR)

[Open interactive lab ↗](https://shahd444.github.io/Ghurair/pages/lab-1.html)

The lab models a payroll application using fictional employee records. It demonstrates why accepting an object identifier from a user is not sufficient to authorize access to that object.

| Vulnerable | Fixed |
| :--- | :--- |
| A valid record identifier can expose another employee's record. | An ownership check prevents unauthorized access and returns a simulated `403 Forbidden` response. |

**Learning outcome:** distinguish authentication from authorization and understand why object-level permission checks must be enforced by a real application's backend.

### 02 — Race Condition

[Open interactive lab ↗](https://shahd444.github.io/Ghurair/pages/lab-2.html)

A coupon redemption simulation compares normal, sequential, and concurrent requests. An asynchronous delay represents a database operation, while an execution timeline illustrates how overlapping actions can affect shared state.

| Vulnerable | Fixed |
| :--- | :--- |
| Two overlapping requests can both observe an unused coupon and succeed. | Reserving the coupon before the asynchronous delay prevents duplicate redemption in the simulation. |

**Learning outcome:** recognize time-of-check/time-of-use problems and the need for atomic operations or appropriate concurrency controls in production systems.

### 03 — Prototype Pollution

[Open interactive lab ↗](https://shahd444.github.io/Ghurair/pages/lab-3.html)

The lab demonstrates how an unsafe recursive merge can affect inherited properties, including simulated administrative roles and debug settings. Experiments use a disposable prototype rather than the browser's global `Object.prototype`.

| Vulnerable | Fixed |
| :--- | :--- |
| Unsafe merging allows dangerous property names to modify the sandbox prototype. | The corrected merge rejects dangerous keys and checks for own properties before merging. |

**Learning outcome:** understand prototype inheritance, validate untrusted object keys, and avoid unsafe recursive merging.

## 🎮 How to Use a Lab

1. Open a security lab from the home page.
2. Read the vulnerability explanation and inspect the highlighted code.
3. Select **Vulnerable** mode and choose a test scenario.
4. Run the experiment and review the displayed result.
5. Switch to **Fixed** mode and repeat the same scenario.
6. Compare the outcomes, review the mitigation, and use **Reset Experiment** to start again.

## 🧰 Technology Stack

| Technology | Purpose |
| :--- | :--- |
| HTML5 | Semantic page structure and interactive lab controls |
| CSS3 | Responsive layouts, visual system, and lab presentation |
| Vanilla JavaScript | Security simulations, DOM manipulation, and shared UI logic |
| Git & GitHub | Collaborative development and version control |
| GitHub Pages | Static website hosting |

## 🏗️ Architecture

The project separates page structure, presentation, shared interface behavior, and lab-specific security logic. Each lab page loads `lab-engine.js` before its own JavaScript file.

```mermaid
flowchart TD
    A[Home Page] --> B[IDOR Lab]
    A --> C[Race Condition Lab]
    A --> D[Prototype Pollution Lab]
    B --> E[Shared Lab UI Engine]
    C --> E
    D --> E
    B --> F[IDOR Simulation]
    C --> G[Concurrency Simulation]
    D --> H[Prototype Sandbox]
    F --> I[Experiment Results]
    G --> I
    H --> I
    E --> I
```

The shared engine handles interface concerns such as code rendering, line highlighting, selection states, and mode switching. Each lab retains its own security simulation logic. This separation improves consistency and makes the project easier to maintain and extend.

## 📁 Project Structure

```text
Ghurair/
├── index.html              # Home page and lab navigation
├── pages/
│   ├── lab-1.html           # IDOR lab
│   ├── lab-2.html           # Race Condition lab
│   └── lab-3.html           # Prototype Pollution lab
├── js/
│   ├── lab-engine.js       # Shared lab presentation helpers
│   ├── lab-1.js             # IDOR simulation and UI behavior
│   ├── lab-2.js             # Concurrency simulation and UI behavior
│   └── lab-3.js             # Prototype sandbox and UI behavior
├── stylesheet/
│   ├── global.css           # Global variables and base styles
│   ├── styles.css           # Header, hero, and home page
│   ├── labs.css             # Lab layouts, code panels, and results
│   └── footer.css           # Shared footer styles
├── .gitignore
└── README.md
```

## 🚀 Getting Started

### Option 1 — Use the live website

Visit **[BreakPoint — Live Demo](https://shahd444.github.io/Ghurair/)**. No installation is required.

### Option 2 — Run locally

Prerequisites: a modern web browser and Git (or download the repository as a ZIP).

```bash
git clone https://github.com/Shahd444/Ghurair.git
cd Ghurair
```

Open `index.html` in your browser, or use the Live Server extension in Visual Studio Code. Alternatively, if Python 3 is installed, run:

```bash
python -m http.server 8000
```

Then open [http://localhost:8000/](http://localhost:8000/).

There are no npm dependencies or environment variables to configure. Google Fonts is an external resource used by the interface; local lab logic does not require a remote API.

## 🧪 Manual Verification

Use this checklist when reviewing changes to the project. It describes expected behavior, not an automated test suite.

| Check | Expected behavior |
| :--- | :--- |
| Home navigation | All three lab links open their corresponding pages. |
| IDOR | Unauthorized record access succeeds in Vulnerable mode and is denied in Fixed mode. |
| Race Condition | Concurrent redemption can succeed twice in Vulnerable mode; only one redemption succeeds in Fixed mode. |
| Prototype Pollution | Sandbox properties are affected in Vulnerable mode and blocked in Fixed mode; the real global prototype remains unchanged. |
| Reset | Each lab returns to its initial experiment state. |
| Responsive layout | Navigation, payload controls, and results remain usable on smaller screens. |

## 🔐 Security & Educational Use

> **Educational use only.** BreakPoint is designed for learning and demonstrating defensive web security concepts in a controlled environment.

- All data and security experiments are simulated locally in the browser; the labs do not send attack requests to external targets.
- Payroll records and employee identities are fictional.
- Prototype pollution experiments are isolated from the real global object prototype.
- The fixed implementations illustrate security principles; they are not substitutes for production-grade authorization, database transactions, validation, or security testing.
- Only test security techniques on systems you own or have explicit permission to assess.

## 📚 References

| Topic | Resources |
| :--- | :--- |
| Web application security | [OWASP Top 10:2025](https://top10.owasp.org/2025/) · [PortSwigger Web Security Academy](https://portswigger.net/web-security) |
| IDOR | [CWE-639](https://cwe.mitre.org/data/definitions/639.html) · [PortSwigger IDOR](https://portswigger.net/web-security/access-control/idor) |
| Race conditions | [CWE-362](https://cwe.mitre.org/data/definitions/362.html) · [PortSwigger Race Conditions](https://portswigger.net/web-security/race-conditions) |
| Prototype pollution | [CWE-1321](https://cwe.mitre.org/data/definitions/1321.html) · [PortSwigger Prototype Pollution](https://portswigger.net/web-security/prototype-pollution) · [CVE-2019-10744](https://nvd.nist.gov/vuln/detail/CVE-2019-10744) |

Each lab page includes additional references and real-world incident context.

## 👥 Contributors

BreakPoint is a collaborative team project combining frontend development, security research, vulnerability simulation, and technical documentation.

<a href="https://github.com/Shahd444/Ghurair/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=Shahd444/Ghurair" alt="GitHub contributors to the Ghurair repository" />
</a>

[View repository contributors →](https://github.com/Shahd444/Ghurair/graphs/contributors)

## 🤝 Contributing

Suggestions, documentation improvements, and bug reports are welcome. For proposed changes, open an [issue](https://github.com/Shahd444/Ghurair/issues) or submit a pull request. Keep lab simulations isolated, preserve the distinction between vulnerable and fixed implementations, and manually verify the expected behavior before submitting changes.

## 📄 License

No license file is included in the supplied project. Contact the repository maintainers for permission and reuse terms.

---

<div align="center">

**BreakPoint — Learn to Break. Build to Protect.**

*Understand the vulnerability. Observe the behavior. Implement the fix.*

[Explore the Labs](https://shahd444.github.io/Ghurair/) · [View Source Code](https://github.com/Shahd444/Ghurair)

If you find this project useful, consider giving the repository a ⭐.

</div>
