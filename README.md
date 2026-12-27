# Catálogo de Peixes — Android

Projeto Android nativo em Kotlin, com interface em português e armazenamento local.

## Recursos
- Cadastro, edição e exclusão de fichas.
- Nome comum, nome científico, tipo de água, data, local, comprimento, peso, método e observações.
- Busca por nome/local e filtro por água doce/salgada.
- Persistência local via SharedPreferences (funciona offline).
- Sem conta, sem analytics e sem envio automático de dados.

## Gerar o APK
Este ambiente de entrega não inclui Android SDK/Gradle, portanto o APK não foi compilado aqui.
Para gerar no Android Studio:
1. Instale Android Studio e o Android SDK (API 35).
2. Abra a pasta `CatalogoDePeixes`.
3. Aguarde a sincronização do Gradle.
4. Use **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
5. O APK de depuração será gerado em `app/build/outputs/apk/debug/app-debug.apk`.

## Observação sobre fotos
O seletor de imagens abre a galeria do Android. A seleção de foto ainda precisa ser ligada à ficha na próxima iteração; os campos de texto e o catálogo já são persistidos localmente.


## Compilação automática na nuvem (GitHub Actions)
O projeto inclui `.github/workflows/build-apk.yml`.
1. Envie esta pasta para um repositório GitHub.
2. Abra a aba **Actions** e execute **Build Android APK** (ou faça push na branch `main`).
3. Quando terminar, abra a execução e baixe o artefato `catalogo-de-peixes-apk`.
4. Dentro do ZIP do artefato estará `app-debug.apk`.

Esse fluxo gera um APK de depuração para instalação/testes. Para distribuição pública, gere e proteja uma chave de assinatura própria e compile uma versão release.
