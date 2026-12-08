# API Segue Coleta

API FastAPI do aplicativo Segue Coleta. A API e o banco ficam separados do projeto Flutter.

## Iniciar no Windows

Execute `iniciar.bat`. Na primeira execução, ele cria o ambiente Python, instala as dependências e inicia o servidor em `http://127.0.0.1:8000`. A documentação fica em `/docs`.

O banco SQLite é criado ao lado de `main.py`, em `segue_coleta.db`. Os arquivos do banco e o ambiente Python são ignorados pelo Git. O primeiro administrador de desenvolvimento usa `admin@seguecoleta.local` e `Admin123!`; configure credenciais próprias antes de qualquer uso fora de desenvolvimento local.

## App Flutter

O aplicativo chama a API por HTTP. Emulador Android: `http://10.0.2.2:8000`. Celular na mesma rede do computador: compile o app com `--dart-define=API_BASE_URL=http://IP_DO_PC:8000`. Por USB com ADB reverse, use `adb reverse tcp:8000 tcp:8000` e `http://127.0.0.1:8000`.
