# Drawing Chat on SignalR

![C#](https://img.shields.io/badge/C%23-.NET-512BD4?style=flat-square&logo=csharp&logoColor=white)
![SignalR](https://img.shields.io/badge/SignalR-realtime-512BD4?style=flat-square&logo=.net&logoColor=white)

Общая доска для рисования в реальном времени на **ASP.NET Core + SignalR**: движения мыши одного участника транслируются всем остальным через Hub.

## Как попробовать

1. Запустить приложение:
   ```bash
   git clone https://github.com/ZemNyux/DrawingChatSignalR.git
   cd DrawingChatSignalR
   dotnet run
   ```
2. Открыть страницу в **нескольких вкладках** браузера.
3. Рисовать мышью в одной вкладке — линии появятся во всех остальных.

## Что демонстрирует

- Передачу координат клиента через SignalR Hub в реальном времени
- Синхронизацию состояния между несколькими пользователями без перезагрузки страницы

## Связанные проекты

- [SignalRChat](https://github.com/ZemNyux/SignalRChat) — текстовый чат на SignalR
- [SignalRChat2.0](https://github.com/ZemNyux/SignalRChat2.0) — чат с логином и историей сообщений в SQL Server
