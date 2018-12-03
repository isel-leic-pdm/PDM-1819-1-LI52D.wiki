## Aula de 10/09/2018
- Apresentação
- Objectivos da disciplina
- Modo de funcionamento
- Regras de avaliação

## Aula de 17/09/2018
- A linguagem Kotlin
    - Motivação para o seu uso
    - Principais critérios de desenho
- Caracterização geral da linguagem
    - Tipificação estática com inferência de tipos
    - *Object-Oriented* com suporte para os estilos imperativo e funcional
        - Mutabilidade disciplinada 
        - Tipos função e *high order functions*
    - *Null safety*
- Recursos:
    - [Referência da linguagem Kotlin](https://kotlinlang.org/docs/reference/)
    - Exercícios: [Kotlin koans](https://kotlinlang.org/docs/tutorials/koans.html)

## Aula de 20/09/2018
- Exercícios em Kotlin
- Implementação de avaliador de expressões aritméticas

## Aula de 24/09/2018
- Continuação da aula anterior

## Aula de 27/09/2018
- Apresentação das soluções para o exercício proposto (avaliador de expressões) 
  - Solução elementar, usando técnicas de principiante (PG level) [expressions_1.0.0](https://github.com/isel-leic-pdm/PDM-1819-1-LI52D/releases/tag/expressions_1.0.0)
  - Solução OO, usando as técnicas OO elementares [expressions_1.1.0](https://github.com/isel-leic-pdm/PDM-1819-1-LI52D/releases/tag/expressions_1.1.0)
  - Solução com abordagem funcional [expressions_2.0.0](https://github.com/isel-leic-pdm/PDM-1819-1-LI52D/releases/tag/expressions_2.0.0)

## Aula de 01/10/2018
- Desenvolvimento de aplicações em Android: Introdução
- Inversion of Control: consequências
- Componente Activity: introdução
    - Ciclo de vida
        - `onCreate`
    - Preservação de estado de apresentação
        - `onSaveInstanceState`
        - `onRestoreInstanceState`

## Aula de 04/10/2018
- Aula prática para iniciação ao desenvolvimento de aplicações em Android
- Especificação de recursos (_resources_) da aplicação:
    - Em função da língua
    - Em função da orientação do dispositivo
    - [Documentação](https://developer.android.com/guide/topics/resources/providing-resources)
- Utilização de `ConstraintLayout` para definição da UI ([documentação](https://developer.android.com/training/constraint-layout/))

## Aula de 08/10/2018
- Componente Activity: continuação
- Manutenção de estado de apresentação durante reconfigurações
    - Salvando-o através de `onSaveInstanceState`
        - Contrato a suportar pelos dados a salvar: `Parcelable`
        - [Documentação](https://developer.android.com/reference/android/os/Parcelable)
    - Retendo-o usando `ViewModel`
        - [Documentação](https://developer.android.com/topic/libraries/architecture/viewmodel)
- Navegação entre activities: introdução
    - _User task_ e _back-stack_
    - Intents: implícitos e explícitos ([documentação](https://developer.android.com/guide/components/intents-filters))
    - `startActivity`, `startActivityForResult` e `onActivityResult`
- Kotlin: continuação
    - [Data classes](https://kotlinlang.org/docs/reference/data-classes.html)
    - [Redefinição de operadores](https://kotlinlang.org/docs/reference/operator-overloading.html)
    - [Métodos de extensão](https://kotlinlang.org/docs/reference/extensions.html)
    - [Expressões objecto e declarações](https://kotlinlang.org/docs/reference/object-declarations.html)
  
Temas fora de âmbito: [Genéricos](https://kotlinlang.org/docs/reference/generics.html) e [funções _inline_](https://kotlinlang.org/docs/reference/inline-functions.html)   
  
## Aula de 11/10/2018
- Aula prática para consolidação dos temas:
    - Navegação entre activities
        - _User tasks_ e _back stack_
        - Ciclo de vida de `Activity`
            - `onStart`, `onResume`, `onPause`, `onStop`, `onCreate` e `onDestroy`
    - Intents implícitos e explícitos
- Documentação:
    - [_Introduction to Activities_](https://developer.android.com/guide/components/activities/intro-activities)
    - [_The activity lifecycle_](https://developer.android.com/guide/components/activities/activity-lifecycle)
    - [_Tasks and back stack_](https://developer.android.com/guide/components/activities/tasks-and-back-stack)

## Aula de 15/10/2018
- Modelo de _threading_ Android:
    - Motivação
    - Consequências
    - [_Processes and threads_](https://developer.android.com/guide/components/processes-and-threads#Threads)
- _Framework_ `AsyncTask`
    - Garantias e limitações
    - [Documentação de referência](https://developer.android.com/reference/android/os/AsyncTask)

## Aula de 18/10/2018
- Aula prática para consolidação dos temas:
    - Modelo de _threading_ Android
    - A biblioteca [Volley](https://developer.android.com/training/volley/)
        - Interface síncrona e assíncrona
    - Operações assíncronas na presença de reconfigurações
    - *Exercício 1:* Tendo como base o exemplo apresentado na aula (`HelloThreadingModel`) criar uma solução para o problema da conclusão da operação assíncrona após a existência de reconfiguração
    - *Exercício 2:* Para familiarização com a framework Volley, implementar uma aplicação Android composta por uma Activity com um botão     que, quando premido, apresenta a informação obtida a partir de endpoint HTTP remoto. Considere os seguintes endpoints:
        - https://www.ecb.europa.eu/stats/eurofxref/eurofxref-daily.xml
        - https://currencylayer.com/
    - Documentação adicional:
        - [XML Parsing](https://developer.android.com/training/basics/network-ops/xml)

## Aula de 22/10/2018
- Operações assíncronas na presença de reconfigurações, revisitadas
- LiveData
    - Motivação
    - Consequências
    - [Documentação](https://developer.android.com/topic/libraries/architecture/livedata)
    - [HelloLiveData demo](https://github.com/isel-leic-pdm/PDM-1819-1-LI52D/releases/tag/hello_live_data_1.0.0)
- Permissões em Android: Introdução
    - [Documentação](https://developer.android.com/guide/topics/permissions/overview)
- A framework [Volley](https://developer.android.com/training/volley/)
    - Desseriação de JSON usando Jackson
- Uso de Recycler View para apresentação de listas
    - [Documentação](https://developer.android.com/guide/topics/ui/layout/recyclerview)
- Apresentação dos conceitos tratados no âmbito de uma aplicação de demonstração
    - [Currency App Demo](https://github.com/isel-leic-pdm/PDM-1819-1-LI52D/releases/tag/currency_app_demo_1.0.0)

## Aula de 29/10/2018
- Considerações acerca do desenho de software
- Princípios [SOLID](http://butunclebob.com/ArticleS.UncleBob.PrinciplesOfOod)
- Alguns padrões de desenho usados na concepção da UI
    - [Movel-View-Controller](https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93controller)
    - [Presentation Model](https://martinfowler.com/eaaDev/PresentationModel.html)
    - [Model-View-ViewModel](https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93viewmodel)
- Armazenamento de dados de preferências do utilizador em Android
    - Motivação
    - Framework SharedPreferences
    - [Documentação](https://developer.android.com/training/data-storage/shared-preferences)

## Aula de 05/11/2018
- Gestão de recursos computacionais em Android
    - Importância relativa dos processos hospedeiros
    - [Documentação](https://developer.android.com/guide/components/activities/process-lifecycle)
- Tipos de componentes Android:
    - `Activity`, `Service` e `Broadcast Receiver`
        - Motivação 
        - Perspectiva histórica
        - Modelo de programação resultante
    - O modelo de programação Android pós API Level 26 (Android 8.0+)
        - Motivação
        - [Documentação](https://developer.android.com/about/versions/oreo/background)

## Aula de 08/11/2018
- Aula prática para realização do trabalho

## Aula de 12/11/2018
- ViewModel e LiveData, revisitados

## Aula de 15/11/2018
- Aula prática para realização do trabalho

## Aula de 19/11/2018
- Componentes Android: [Broadcast Receiver](https://developer.android.com/guide/components/broadcasts)
    - Motivação
    - Ciclo de vida
    - Modelo de threading
    - Tipos de registo:
        - Declarativo
        - Programático
- Considerações acerca do desenho de software
    - Arquitectura de aplicações Android
    - [Guia Oficial](https://developer.android.com/jetpack/docs/guide)
- Padrões de desenho a considerar:
    - [Data Transfer Object (DTO)](https://martinfowler.com/eaaCatalog/dataTransferObject.html)
    - [Domain Model](https://martinfowler.com/eaaCatalog/domainModel.html)
    - [Repository](https://martinfowler.com/eaaCatalog/repository.html)
    - Aplicabilidade na aplicação CurrenciesApp desenvolvida nas aulas

## Aula de 22/11/2018
- Armazenamento persistente de dados em Android
    - Ferramenta de ORM (Object-Relational Mapping): [Room](https://developer.android.com/training/data-storage/room/)
    - Aplicabilidade na aplicação CurrenciesApp (i.e. CurrencyWRoom) desenvolvida nas aulas
- Agendamento de trabalho a ser executado em background (i.e. _non user facing_)
    - A API `WorkManager`:
        - Motivação
        - Modelo de programação 
        - Modelo de threading
    - [Documentação](https://developer.android.com/topic/libraries/architecture/workmanager/)
    - Aplicabilidade na aplicação CurrenciesApp (i.e. CurrencyFullApp) desenvolvida nas aulas

## Aula de 26/11/2018
- A API `NotificationManager`
    - Motivação
    - Modelo de programação
    - [Documentação](https://developer.android.com/guide/topics/ui/notifiers/notifications)
    - Aplicabilidade no âmbito da aplicação CurrenciesApp (i.e. CurrencyFullApp) desenvolvida nas aulas

## Aula de 29/11/2018
- Aula prática para realização do trabalho
- Apresentação do suporte Firebase para implementação da componente de instant messaging do trabalho
- Cloud Firestore
    - [Get started with Cloud Firestore](https://firebase.google.com/docs/firestore/quickstart)
    - [Add Firebase to your Android Project](https://firebase.google.com/docs/android/setup)

## Aula de 03/12/2018
- Aula prática para realização do trabalho

## Aula de 06/12/2018
- Aula prática para realização do trabalho
