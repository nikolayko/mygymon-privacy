---
layout: default
title: Política de Privacidade do MyGymOn
permalink: /pt-br/
---

# Política de Privacidade do MyGymOn

[Українська]({{ '/' | relative_url }}) · [English]({{ '/en/' | relative_url }}) · [Polski]({{ '/pl/' | relative_url }}) · [Deutsch]({{ '/de/' | relative_url }}) · [Español]({{ '/es/' | relative_url }}) · [Français]({{ '/fr/' | relative_url }}) · **Português (Brasil)** · [Türkçe]({{ '/tr/' | relative_url }}) · [Exclusão de conta]({{ '/delete-account/' | relative_url }})

**Última atualização:** 18 de dezembro de 2026  
**Desenvolvedor:** {{ site.developer }}  
**Contato para dúvidas sobre dados:** [{{ site.contact_email }}](mailto:{{ site.contact_email }})

Esta política explica quais dados o app MyGymOn para Android (pacote `com.mygymon.app`) trata e o que você pode fazer com eles.

## 1. Resumo

- Seus treinos, programas, peso e perfil ficam **armazenados somente no seu celular**.
- O login com Google é necessário **apenas para os recursos de amigos** (ranking, pedidos, incentivos). O app funciona totalmente sem ele.
- A versão gratuita mostra **anúncios do Google AdMob** (nunca durante um treino). A assinatura **MyGymOn Pro** (mensal ou anual) os remove. Pedimos seu consentimento onde a lei exige. Veja a seção 5.
- Não vendemos seus dados.

## 2. Dados que ficam no dispositivo

Treinos, exercícios, programas próprios, perfil (nome, idade, sexo, altura, peso, objetivo), configurações, lembretes e os arquivos de backup que você mesmo cria. Esses dados não são enviados para nós nem para terceiros. Eles são removidos quando você desinstala o app ou limpa seus dados. O Coach do app roda no seu dispositivo e suas perguntas não são enviadas a lugar nenhum.

## 3. Dados de amigos (somente após login com Google)

Se você entrar com o Google, o app usa o **Firebase Authentication** e o **Cloud Firestore** (serviços do Google). São tratados:

- o identificador da sua conta Google, e-mail e nome (mantidos pelo Firebase Authentication) e um link para a foto de perfil, se houver;
- seu apelido único (`@handle`) e nome de exibição;
- estatísticas do ranking: nível, XP, sequência de treinos, maior sequência, total de treinos, número de conquistas, XP e treinos da semana, data do último treino;
- pedidos de amizade e sua lista de amigos;
- incentivos (um por amigo por semana).

Seu peso corporal, altura, idade, histórico de exercícios e anotações **não são enviados**. A exibição da sua sequência pode ser desativada no app.

Suas estatísticas são vistas por você e pelos seus **amigos aceitos**. Outros usuários só veem seu apelido e nome de exibição se conhecerem seu apelido, QR code ou link. A busca por apelido pode ser desativada nas configurações.

Os dados de amigos ficam no Cloud Firestore na Europa (multirregião `eur3`). Eles são criptografados em trânsito (TLS) e o acesso é limitado por regras de segurança do banco de dados.

Base legal (GDPR/LGPD): fornecimento do recurso que você escolhe usar ao entrar (execução do serviço solicitado).

## 4. Permissões

- **Câmera**: somente para ler o QR code de um amigo. As imagens não são salvas nem enviadas.
- **Notificações**: apenas lembretes locais de treino.
- **Vibração**: retorno tátil durante treinos e lembretes.
- **Internet**: para os recursos de amigos e o Google Play.
- **ID de publicidade**: usado pelo Google AdMob para exibir e medir anúncios (somente versão gratuita). Você pode redefini-lo ou excluí-lo nas configurações do Android.

## 5. Publicidade e consentimento

A versão gratuita exibe anúncios do **Google AdMob**: banners em telas de consulta (nunca durante um treino), cards nativos em Histórico e Progresso, um vídeo opcional com recompensa que libera alguns recursos Pro por 24 horas e um anúncio em tela cheia que pode aparecer após um treino concluído. A assinatura **MyGymOn Pro** (mensal ou anual) remove todos os anúncios.

Para exibir e medir anúncios, o Google AdMob e seus parceiros podem coletar e processar o ID de publicidade do dispositivo, o endereço IP (localização aproximada), informações do dispositivo e do app, interações com anúncios e diagnósticos. Não damos aos anunciantes acesso aos seus treinos, perfil, peso ou dados de amigos.

No EEE, no Reino Unido e na Suíça, e onde a lei exigir, pedimos seu consentimento pela User Messaging Platform do Google antes de solicitar anúncios. Você pode alterar sua escolha a qualquer momento no app (Configurações → Privacidade de anúncios). Onde leis estaduais dos EUA se aplicarem, você pode escolher “Não vender nem compartilhar meus dados” da mesma forma. Também é possível redefinir ou excluir o ID de publicidade, ou desativar anúncios personalizados, nas configurações do sistema Android. Base legal (LGPD/GDPR): seu consentimento. O conteúdo dos anúncios é limitado a material adequado ao público geral (PG ou inferior).

## 6. Compras

As assinaturas do MyGymOn Pro são processadas pelo Google Play. O Google trata os dados de pagamento; nós não os vemos. Recebemos apenas o status da assinatura.

## 7. Retenção

Os dados de amigos são mantidos até você excluir a conta. Depois disso, seu perfil, apelido, estatísticas e vínculos de amizade são removidos. Os incentivos que você enviou permanecem nos perfis dos destinatários sem o seu nome (resta apenas um identificador técnico) e desaparecem quando o destinatário exclui a conta.

## 8. Seus direitos

Você pode solicitar uma cópia dos seus dados, corrigi-los, excluir sua conta, restringir ou se opor ao tratamento e apresentar reclamação à autoridade de proteção de dados do seu país. Você pode excluir a conta no app ou por e-mail (veja [Exclusão de conta]({{ '/delete-account/' | relative_url }})). Dúvidas: [{{ site.contact_email }}](mailto:{{ site.contact_email }}).

## 9. Crianças

O app não se destina a menores de 16 anos e não coletamos dados deles de forma consciente.

## 10. Terceiros

O Google LLC (Firebase Authentication, Cloud Firestore, Google Play) trata dados conforme seus próprios termos e política de privacidade. O Google pode tratar dados na UE e em outros países, incluindo os EUA, com base em cláusulas contratuais padrão. O Google AdMob e a User Messaging Platform do Google processam dados de publicidade e de consentimento conforme descrito na seção 5.

## 11. Alterações

Se esta política mudar, atualizaremos a data acima. Mudanças relevantes serão mostradas no app.
