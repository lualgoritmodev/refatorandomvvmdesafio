# Cadastro de produtos com MVVM e Room

Refatoração do desafio Android de cadastro de produtos em Kotlin. Mantém o fluxo de cadastro, lista e detalhe e passa a persistir os dados no dispositivo com Room.

## Onde começar no código

A camada `ui` contém as telas e os ViewModels. Em `domain` ficam o modelo, o repositório e o caso de uso. A camada `data` contém o banco local e o DAO. Compare com a [primeira versão do desafio](https://github.com/lualgoritmodev/desafioandroidcore).

## Como explorar localmente

Abra a raiz no Android Studio, sincronize o Gradle e execute o módulo `app` em um emulador ou aparelho com Android API 21 ou superior.

## Origem do projeto

Este projeto foi desenvolvido originalmente na minha conta anterior, [`lualgoritmo`](https://github.com/lualgoritmo/RefatorandoMVVMDesafio). Trouxe o repositório para esta conta com o histórico de commits preservado.
