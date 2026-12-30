# Segurança

- Reporte vulnerabilidades de forma privada ao mantenedor (GitHub Security Advisories / contato do perfil), nunca em issue pública com dados sensíveis.
- Segredos só em variáveis de ambiente/cofre; nunca no repositório, chat ou logs.
- Dependências: Dependabot + SCA no CI; atualizações revisadas por humano antes do merge.
- Código gerado com IA passa por revisão humana, testes e CI antes de produção (supervisão humana, princípio Red Hat/NCSC).
