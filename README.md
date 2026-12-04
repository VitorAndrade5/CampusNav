# CampusNav

CampusNav é um aplicativo móvel multiplataforma desenvolvido em **Flutter** para simplificar a navegação pelo campus e facilitar a orientação em ambientes internos.

O projeto foi criado para a disciplina **Mobile Device Development II** e demonstra princípios de UI/UX, um Design System próprio, padrões de projeto e integração com APIs REST.

## Funcionalidades

- Navegação e pesquisa de locais no campus
- Informações de bloco, andar e disponibilidade
- Cards de locais com diferentes estados
- Design System reutilizável
- Componentes de interface padronizados
- Validação de formulários
- Cliente HTTP com suporte a autenticação
- Estrutura preparada para dados locais ou remotos

## Design System

O projeto inclui componentes reutilizáveis e tokens visuais:

- `AppColors`, `AppTypography`, `AppSpacing` e `AppRadius`
- `AppButton`
- `AppTextField`
- `LocationCard`
- Estados de disponibilidade, como disponível, ocupado, fechado e manutenção

Os componentes podem ser visualizados em `main_sample.dart`, que funciona como uma página de demonstração do Design System.

## Arquitetura

A organização atual separa responsabilidades em componentes, modelos e repositórios:

| Arquivo | Responsabilidade |
|---|---|
| `main_sample.dart` | Ponto de demonstração da interface |
| `app_tokens.dart` | Cores, tipografia, espaçamento e tema |
| `app_button.dart` | Botão reutilizável e seus estados |
| `app_text_field.dart` | Campo de texto e validadores |
| `location_card.dart` | Cartão de apresentação de um local |
| `location_model.dart` | Modelo de dados de localização |
| `location_repository.dart` | Contrato de acesso aos locais |
| `mock_location_repository.dart` | Implementação com dados simulados |
| `route_step.dart` | Representação de etapas de uma rota |
| `route_step_factory.dart` | Criação de etapas de navegação |
| `api_client.dart` | Cliente HTTP REST e tratamento de erros |

## Tecnologias

- Flutter
- Dart
- HTTP package
- Provider
- Material Design
- REST API

## Pré-requisitos

Antes de executar o projeto, certifique-se de ter:

- Flutter SDK instalado
- Dart SDK
- Android Studio ou VS Code
- Emulador, dispositivo físico ou navegador configurado

O projeto requer Flutter/Dart compatível com:

```yaml
environment:
  sdk: '>=3.0.0 <4.0.0'
```

## Como executar

1. Clone o repositório:

```bash
git clone https://github.com/VitorAndrade5/CampusNav.git
cd CampusNav
```

2. Instale as dependências:

```bash
flutter pub get
```

3. Execute o projeto:

```bash
flutter run
```

Para abrir diretamente o showcase do Design System:

```bash
flutter run -t main_sample.dart
```

## Integração com API

O `ApiClient` utiliza o padrão Singleton e fornece métodos para operações REST:

```dart
ApiClient.instance.configure(
  baseUrl: 'https://api.campusnav.edu/v1',
);

final locations = await ApiClient.instance.get('/locations');
```

O cliente suporta:

- `GET`
- `POST`
- `PUT`
- `DELETE`
- Timeout configurável
- Token Bearer
- Exceções padronizadas com `ApiException`

## Padrões utilizados

- Singleton: cliente HTTP centralizado
- Repository Pattern: abstração do acesso aos dados
- Factory Pattern: criação de etapas de rota
- Separação entre componentes visuais e dados
- Design System baseado em tokens

## Validação

Execute a análise estática do código:

```bash
flutter analyze
```

## Estrutura do repositório

```text
CampusNav/
├── main_sample.dart
├── app_tokens.dart
├── app_button.dart
├── app_text_field.dart
├── location_card.dart
├── location.dart
├── location_model.dart
├── location_repository.dart
├── mock_location_repository.dart
├── route_step.dart
├── route_step_factory.dart
├── api_client.dart
├── pubspec.yaml
└── pubspec.lock
```

## Autoria

Desenvolvido por **Vitor Andrade**.

Projeto acadêmico da disciplina Mobile Device Development II.
