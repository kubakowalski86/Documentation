# Documentation

🔴 UPGRADE RISK & DISRUPTION
"Won't upgrading break all our Quality Gates across 700+ projects overnight?"

Yes — but only if you skip one admin step. Enable Sandbox in Administration → Configuration → Analysis Scope → Sandbox before the first post-upgrade analysis. New issues triggered by rule changes are quarantined and won't touch gate status. Zero pipeline disruption. This is the single most operationally important step in the whole upgrade.

"What if someone runs an analysis before the admin enables Sandbox?"

Then the new issues fire immediately against the gate. The mitigation is to upgrade in a controlled sequence: upgrade the SonarQube instance, enable Sandbox, then allow pipelines to run. Document this as a change management step and gate the deployment behind it.

"Can we roll back if something goes wrong?"

Yes. LTA upgrades are reversible if you have a database backup taken before upgrade. Standard SonarQube upgrade guidance is: backup DB → upgrade → verify. If Sandbox is enabled, the risk of "something going wrong" is almost entirely eliminated anyway.

"Why upgrade now rather than wait for 2027 LTA?"

Two reasons. First, 2025.1 LTA loses active support 6 months after 2026.1 GA — we'd be running unsupported software. Second, the specific gaps in our data (Copilot blind spot, 54 blocker vulns, 977 OWASP violations) get worse over time, not better. Every sprint we delay is more AI-generated code going unverified.


🔴 FEATURES & TECHNICAL ACCURACY
"Does GitHub Copilot actually integrate with SonarQube, or is this marketing?"

It's real and technical. SonarQube 2026.1 ships an MCP Server — a Model Context Protocol endpoint. Copilot and other AI agents (Cursor, Claude Code, Windsurf) can query it directly. When Copilot generates a C# method, the MCP Server returns quality and security findings before the code is committed. It's a pull, not a push — no magic, just an API.

"AI CodeFix sounds risky — does our code get sent to OpenAI?"

No. This uses the Bring Your Own Model pattern via your Azure OpenAI subscription. The fix request goes to our own Azure OpenAI endpoint inside our perimeter. Source code never reaches OpenAI's public services. This was a specific design requirement Sonar built in for enterprise data classification compliance.

"What exactly does 'deep dataflow detection' mean — and why didn't 2025.1 have it?"

In 2025.1, the null-deref analyser only tracked within a single method body. So if GetById() returned null and GetOrder() dereferenced it three lines later in a different method, it was invisible. 2026.1 tracks the data flow across method call chains — up to N hops. This is standard taint analysis that other enterprise SAST tools have had for years; SonarQube just extended it significantly in this release.

"300+ false positives eliminated — how is that measured?"

Sonar's own testing against their top-1,000 C# library corpus. The specific patterns causing the FPs were primary constructors, collection expressions [1,2,3], the field keyword, and null-conditional assignment ??= — all C# 12/13/14 features that 2025.1's rule engine misread. You can verify by running 2025.1 against any modern C# 12+ project and counting S2637/S1168 violations on dependency-injected constructors.

"Is the OWASP LLM Top 10 actually useful or just a checkbox?"

It's genuinely useful if your teams are calling Azure OpenAI APIs or building Copilot extensions. It detects prompt injection (LLM01) — unsanitised user input fed directly to an LLM — and sensitive data in system prompts (LLM06). Both are real patterns we'll have in codebases as AI features grow. For teams not touching LLM APIs yet, it's low noise — no findings, no overhead.

"What's the difference between SCA and what Xray already does?"

Xray scans built artifacts for known CVEs — it works on binaries after build. SonarQube SCA scans source dependencies at analysis time — it works on your .csproj, packages.lock.json, and conanfile.txt before build. They're complementary: Sonar catches it earlier in the pipeline, Xray is the final safety net before Artifactory promotion. The JFrog evidence push connects both results to the same artifact record.

"The malicious NuGet package detection — is it real-time or just a static list?"

It queries the OSSF (Open Source Security Foundation) database at analysis time. The database is continuously updated from multiple threat intelligence feeds. "Real-time" in the sense that each analysis checks the current database state — not cached from install time. For typosquatting, it checks name similarity against known packages; for compromised packages, it checks OSSF scorecard data.


🔴 LICENSING & COST
"Do we need to buy a higher licence tier for these features?"

Some features require Enterprise Edition or above: OWASP LLM Top 10 reporting, OWASP MASVS, and the JFrog Evidence Collection integration. Most features — AI CodeFix, C#14 support, Deep Dataflow, Secrets Detection, NuGet scanning, Pipeline YAML scanning, Sandbox — are available at Developer Edition and above. Confirm your current tier before presenting specific features as available.

"The JFrog evidence push — do we need a special JFrog licence too?"

Yes. JFrog Evidence Collection is part of JFrog's Release Lifecycle Management features, which requires a specific module to be enabled in your Artifactory instance. This is separate from the base Xray licence. Check with your JFrog account team — it may be included in your current contract or require an upgrade.

"AI CodeFix requires Azure OpenAI — is that an additional cost?"

Yes, you pay Azure OpenAI token costs for each fix suggestion generated. In practice this is very low — a fix suggestion is typically a few hundred tokens. Estimate: a team of 20 developers accepting 5 fixes/day costs roughly a few dollars per month at GPT-4o pricing. Not a budgetary concern, but worth acknowledging.


🔴 SERVICENOW & JFROG INTEGRATION
"Is there a native ServiceNow plugin or are we building custom code?"

There is no native plugin. The integration is: SonarQube webhook → Azure Function (C#, ~100 lines) → ServiceNow REST API. This is the standard industry pattern and it's maintainable. The Azure Function is simple, stateless, and can be deployed to your existing Function App. It's a one-time build, not ongoing custom development.

"What happens if the Azure Function goes down — do we miss incidents?"

SonarQube webhooks retry on failure with exponential backoff. If the Function is down temporarily, the webhook will retry. For critical gate failures, you can also add a secondary channel (e.g., a direct Teams webhook as a backup) so alerts aren't solely dependent on the Function path.

"Can the JFrog evidence be tampered with?"

No. The evidence is cryptographically signed by the JFrog CLI using your JFrog signing key before attachment to the artifact. Any modification would invalidate the signature. This is exactly why it's useful for audit — it's immutable proof of the gate status at the moment of release.

"What if the gate was FAILED but we released anyway — does the evidence show that?"

Yes, permanently. A FAILED gate at release time stays FAILED in the evidence record even after the code is fixed later. This is intentional — it's a historical record of what the code's quality was at the time of release, not what it is today. For auditors, this is actually a feature: it shows honest, tamper-proof history.


🔴 OUR SPECIFIC SITUATION
"Why is our gate failure rate 20%? Isn't that proof SonarQube isn't working?"

The opposite — it's proof it is working. A 0% failure rate would mean either perfect code (unlikely) or a gate with no teeth. 20% means 210 projects have real issues being caught. The question is whether those teams are fixing them or ignoring them. 2026.1's IDE integration and AI CodeFix are designed to reduce the friction of fixing, which should drive that number down organically.

"Our 2.3M maintainability issues — isn't that just noise we've learned to ignore?"

Exactly the problem. When developers learn to ignore SonarQube findings, the tool loses its value entirely. The 2026.1 C#14 update removes a significant portion of FPs that contribute to that number — particularly on modern C# patterns. Once the noise drops, real issues become visible again. We need to recalibrate the signal-to-noise ratio.

"We have 4,600+ projects with no coverage data. Doesn't that mean coverage gating is pointless?"

Coverage gating on new code is still meaningful even without baseline data. The "new code" approach means: we only gate coverage on code written from today forward. Legacy unmeasured code doesn't block anything — it's a separate backlog. The MCP Server + IDE plugin helps engineers see coverage gaps as they write, which is where behaviour change happens.

"AppScan already covers our security scanning. Isn't this redundant?"

AppScan is DAST — it finds runtime vulnerabilities in deployed applications. SonarQube is SAST — it finds vulnerabilities in source code at commit time. They operate at different stages and catch different things. Our 436 A3-Injection findings are source code SQL injection patterns — AppScan cannot catch those because it needs a running application. SonarQube catches them before the code ever runs.
