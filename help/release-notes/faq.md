---
title: Perguntas frequentes
description: Perguntas frequentes sobre o AEM 6.5 LTS.
solution: Experience Manager
feature: Release Information
role: User,Admin,Developer
exl-id: d18c9dc3-fdcc-4558-b9b6-ecf1ce61048a
product_v2:
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
feature_v2:
  - id: ed762d86-a04b-452b-a08f-86359bb8ff27
    internal-label: Configuration and operations
subfeature_v2:
  - id: c21ccc2b-e0c8-4853-bf41-f12259ed93f8
    internal-label: Release information
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
source-git-commit: 82ce00b2fc8e8cb0acef68aa1485e91e2936f018
workflow-type: tm+mt
source-wordcount: '547'
ht-degree: 60%
---
# Perguntas frequentes sobre o AEM 6.5 LTS {#faq}

Esta página tem como objetivo responder a algumas perguntas frequentes sobre o AEM 6.5 LTS.

## Qual é a finalidade da versão AEM 6.5 LTS?

A Adobe está comprometida com a segurança e a estabilidade dos aplicativos que fornece. O Suporte de longo prazo (LTS) do AEM 6.5 fornece a base para atualizações futuras do AEM 6.5. Notavelmente, o AEM 6.5 LTS inclui suporte para o Oracle Java 17 e Java 21, e é a ramificação da AEM que recebe novos recursos e inovações da AEM.

## Sou um cliente local, o que acontece se eu não atualizar para o AEM 6.5 LTS?

O AEM 6.5 LTS inclui atualizações importantes de segurança e estabilidade, incluindo suporte para Oracle Java 17 e Java 21. Recomenda-se que as organizações planejem uma atualização para a versão 6.5 da LTS. A Adobe continua a oferecer suporte ao AEM 6.5 até 28 de fevereiro de 2027. Consulte o [roteiro](https://experienceleague.adobe.com/pt-br/docs/experience-manager-release-information/aem-release-updates/update-releases-roadmap#aem65) para obter mais detalhes.

## Minhas personalizações e integrações existentes serão afetadas se eu atualizar para o AEM 6.5 LTS?

Embora o AEM 6.5 LTS tenha como objetivo manter a compatibilidade com versões anteriores, alguns recursos e artefatos herdados foram removidos.
É essencial conferir as [notas de versão](/help/release-notes/release-notes.md#deprecated-and-removed-features) e usar a [ferramenta AEM Analyzer](/help/sites-deploying/aem-analyzer.md) para avaliar o impacto nas suas personalizações e integrações.

## Como posso garantir uma transição bem-sucedida para o AEM 6.5 LTS?

Para garantir uma transição bem-sucedida, é recomendável fazer o seguinte:

* Conferir as [notas de versão](/help/release-notes/release-notes.md) e a documentação detalhadamente.
* Usar a [ferramenta AEM Analyzer](/help/sites-deploying/aem-analyzer.md) para avaliar a complexidade do upgrade.
* Planejar e dedicar tempo e recursos suficientes ao processo de upgrade.
* Interagir com as sessões de suporte e habilitação da Adobe para obter orientação e assistência.

## O que são os pacotes de serviços do AEM 6.5 LTS?

Os pacotes de serviços do AEM 6.5 LTS são uma atualização cumulativa que inclui todas as correções e melhorias feitas no AEM 6.5 LTS desde o lançamento inicial. É recomendável aplicar o pacote de serviços mais recente para garantir que a sua instância do AEM esteja atualizada com os recursos e patches de segurança mais recentes.

## Estou usando o AEM 6.5; posso fazer o upgrade diretamente para o pacote de serviços do AEM 6.5 LTS sem fazer o upgrade para a versão AEM 6.5 LTS GA?

Sim, você pode fazer o upgrade diretamente do AEM 6.5 para qualquer pacote de serviços do AEM 6.5 LTS. É recomendável revisar as [notas de versão](/help/release-notes/release-notes.md) e a seção [Fazer upgrade para o AEM 6.5 LTS](/help/sites-deploying/upgrade.md).

## Estou usando o AEM 6.5 LTS GA; preciso fazer alterações no código para fazer o upgrade para os pacote sde serviços do AEM 6.5 LTS?

Não, não é necessário fazer alterações no código para fazer o upgrade do AEM 6.5 LTS para os pacotes de serviços do AEM 6.5 LTS. No entanto, é sempre recomendável revisar as [notas de versão](/help/release-notes/release-notes.md) e testar as suas personalizações e integrações em um ambiente de preparo antes de aplicar o pacote de serviços à sua instância de produção.

## Desejo criar uma nova configuração do AEM 6.5 LTS. Posso começar diretamente com o AEM 6.5 LTS Service Pack?

Sim, você pode configurar diretamente um novo AEM 6.5 LTS Service Pack sem configurar o build AEM 6.5 LTS GA. É recomendável revisar as [notas de versão](/help/release-notes/release-notes.md) e a seção [Instalação independente personalizada](/help/sites-deploying/custom-standalone-install.md) para mais detalhes.
