# Adaptive engineering and evaluation review — volumeok

2026-12-15 | Documentary review / PROPOSED / tests NOT_RUN. Scope: repository entrypoint and open PR metadata; not a full source, runtime or security audit.

## Observed baseline
README.md: aplicação Android para prontidão de áudio/volume, com atenção a DND, opt-in e limites de intervenção.

## Method selection and rationale
Engenharia de requisitos orientada a riscos e UX; contratos de estado/permission gates e testes de propriedades para lógica determinística; avaliações reais por dispositivo/OEM para APIs de áudio e acessibilidade. Escolher métodos segundo versões e restrições atuais do Android.

## Candidate qualification scenarios
Permissão negada ou estado não verificável resulta em UNKNOWN ou aviso, não falsa prontidão; respeitar opt-in, DND, interrupção pelo usuário e limites de volume. Testar restauração e ausência de escalada automática; observar áudio real com consentimento e nível seguro.

## Boundaries and next evidence
Não forçar volume máximo, reproduzir áudio inesperadamente ou afirmar compatibilidade sem dispositivo real. PRs de dependências permanecem independentes.

## Adaptive lifecycle decision
Before material discovery, development, audit, correction or promotion inspect actual code, requirements, tests, prior decisions and risk. Compare the current approach, alternative approaches (including novel ones), hybrid and simplification/no change. Research up-to-date primary sources when it can change a material decision; record date/version, evidence, fit, cost and limitations; if unavailable or unauthorized say so. No fixed methodology registry, mandatory TDD or indiscriminate removal of deterministic checks. Audit whether tests protect a capability or essential contract; accept alternate valid solutions; preserve approved criteria/frozen regressions, test negative and benign controls, distinguish real execution from mock, and qualify the grader. Reassess when evidence changes. Use the smallest sufficient process; no new dependencies, universal gate or metric-count target. All proposed examples NOT_RUN.

## Research leads (recheck at adoption)
- https://developer.android.com/training/testing/fundamentals
- https://www.w3.org/WAI/test-evaluate/

## Worked Android capability and user validation (NOT_RUN)

Inspect approved audio, permission, DND, opt-in and lifecycle contracts, then map supported Android/OEM versions rather than assuming identical APIs. Synthetic state cases: user opted out, DND active, permission revoked, and permitted readiness check. Denial or unknown state must not be treated as verified readiness; no unauthorized volume escalation. Confirm actual UI state and system interaction on an authorized device, with bounded safe audio level/consent where observation is needed. Mock state tests verify logic only. Compare current native API use with a smaller alternative and retain if adequate; recheck official version constraints when material. Record device/API, app revision, permissions, observed notification/audio state, restore behavior and gaps; human usability and physical audio remain separate. [Android testing](https://developer.android.com/training/testing/fundamentals), [W3C evaluation](https://www.w3.org/WAI/test-evaluate/).

### Auditoria do contrato de segurança de sessão (2026-12-15)

Baseline `c636cc4b2f84cdb6fe8795c5a1e83e573bbc3207`, 84 blobs. [SafeSoundTestSessionTest.kt](https://github.com/Soturine/volumeok/blob/c636cc4b2f84cdb6fe8795c5a1e83e573bbc3207/app/src/test/java/com/soturine/volumeok/application/SafeSoundTestSessionTest.kt) testa início explícito, confirmação humana após playback, próximo passo limitado com retry explícito, nunca solicitar máximo, cancelamento imediato/idempotente, callback antigo, audio focus rejeitado e apenas um playback ativo. São garantias de segurança e consentimento; não remover sob argumento de metodologia adaptativa.

Distinguir requisito de uma chamada ativa/efeito de contagem interna do fake. Validar via sequência de estado, chamadas observadas, cancelamento e callback tardio; uma alternativa interna que preserva limites e controle humano pode passar, mas aumento não solicitado, loop, máximo ou sucesso declarado sem confirmação não. Verificar testes de instrumentação existentes antes de acrescentar. Simulação de player não prova intensidade sonora, audibilidade ou comportamento de todo dispositivo. Futuro teste físico só com volume seguro, consentimento, método e dispositivo registrados; não tocar áudio nesta revisão. Comparar arquitetura atual, ajustes locais e alternativas pelo risco/UX, preservando ADRs de proteção de background. Consultar documentação Android atual ([audio focus](https://developer.android.com/media/optimize/audio-focus), [testing](https://developer.android.com/training/testing)). Sem teste ou alteração. NOT_RUN.
