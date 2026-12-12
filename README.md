![header](https://capsule-render.vercel.app/api?type=waving&color=0:4F46E5,100:9333EA&height=220&section=header&text=Keith%20Pottratz&fontSize=55&fontColor=ffffff&animation=fadeIn&fontAlignY=35&desc=Algorithms%20%7C%20Systems%20%7C%20Research&descAlignY=55&descAlign=50)

# Hi, I'm Keith 👋

Software engineer and Navy veteran. B.S. in Computer Science from SNHU, now working on an M.S. in Computer Science (Software Engineering) at LSU.

I build tools that hold up in the real world: crash reporting for C++ apps, a public election forecast that grades itself, and research into faster sorting on modern CPUs. I care about performance, reliability, and code that someone else can pick up and understand.

---

## 🔧 Featured Projects

| Project | What it is | Stack |
|---|---|---|
| **[CrashCatch](https://github.com/keithpotz/CrashCatch)** <br> ![CI](https://github.com/keithpotz/CrashCatch/actions/workflows/build.yml/badge.svg) | Single header crash reporting library for C++17. Writes `.dmp` and readable `.txt` reports with accurate crash site stack traces on Windows, Linux, and macOS. No external dependencies. | C++, CMake, vcpkg, Conan |
| **[CrashCatch Analyze](https://github.com/keithpotz/Crash-Catch-Analyzer-Release)** | Native Windows desktop app that turns crash dumps into readable reports: symbolication, plain English explanations, Unreal Engine awareness, dump comparison, and PDF export. | Windows, C++ |
| **[The Ledger Forecast](https://github.com/keithpotz/Election-Prediction)** | Polls first, nonpartisan forecast of every 2026 Senate, governor, and House race. Pollster adjusted averages blended with a fundamentals model, 20,000 simulations per run, graded publicly against the results. | Python, Streamlit, PostgreSQL |
| **[CS499 Capstone](https://github.com/keithpotz/CS499)** | SNHU capstone ePortfolio ([live site](https://keithpotz.github.io/CS499)). Three enhanced artifacts: a hardened Java contact system (OWASP validation, thread safety, audit logging), a sorting engine for an Android inventory app, and a normalized database redesign. | Java, Android, SQL |
| **[DownloadFolderChanger](https://github.com/keithpotz/DownloadFolderChanger)** | Windows utility to set or reset the default Downloads folder, with write access checks, registry backups, and automatic Explorer restart. | VB.NET, WinForms |

---

## ⚙️ How I Ship

- **CrashCatch:** every push and pull request to `main` builds on Windows and Linux, then runs crash tests that deliberately crash the program and verify the report was written correctly. Docs deploy to GitHub Pages automatically.
- **DownloadFolderChanger:** builds on every push. Tagging a version triggers a release pipeline that builds, packages, and publishes the release with generated notes.
- **The Ledger Forecast:** a scheduled daily pipeline pulls fresh polls, runs data checks, and publishes the new forecast, backed by a pytest suite.

---

## 🔬 Current Research

**HybridSort:** a cache efficient, SIMD parallel sorting algorithm. The paper is being reworked after review at ACM, and the code will be released with it.

**Interests:** algorithms and complexity · high performance computing (SIMD, cache efficient systems) · cross platform systems and crash resilience

---

## 🛠️ Tech

![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Java](https://img.shields.io/badge/Java-007396?style=for-the-badge&logo=openjdk&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=postgresql&logoColor=white)
![AVX2](https://img.shields.io/badge/AVX2-0A84FF?style=for-the-badge&logo=intel&logoColor=white)
![OpenMP](https://img.shields.io/badge/OpenMP-000000?style=for-the-badge&logo=openmp&logoColor=white)
![CMake](https://img.shields.io/badge/CMake-064F8C?style=for-the-badge&logo=cmake&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Android](https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)

---

## 📫 Connect

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/keith-pottratz/)
[![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:keithpotz@gmail.com)
[![Substack](https://img.shields.io/badge/The%20Ledger-FF6719?style=for-the-badge&logo=substack&logoColor=white)](https://theledgerforcast.substack.com)

![footer](https://capsule-render.vercel.app/api?type=waving&color=0:4F46E5,100:9333EA&height=120&section=footer)
