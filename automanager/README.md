# Automanager — Instruções de execução (Java 17)

Projeto configurado para Java 17 e Spring Boot 2.7.x.

Requisitos
- JDK 17 (recomendo Temurin/Adoptium)
- Maven (wrapper incluído no projeto)

Como preparar o ambiente (Windows PowerShell)
1. Instalar JDK 17 (se ainda não instalado). Exemplo com winget:
   ```powershell
   winget install --id EclipseAdoptium.Temurin.17.JDK -e
   ```
2. Abra um novo PowerShell para carregar as variáveis de usuário.

Executar build e testes
```powershell
# (opcional) configurar JAVA_HOME temporariamente na sessão atual
$env:JAVA_HOME = 'C:\Program Files\Eclipse Adoptium\jdk-17.0.17.10-hotspot'
$env:PATH = "$env:JAVA_HOME\bin;" + $env:PATH
cd C:\Users\Diurno\atviv-autobots-microservico-spring\automanager
# Compilar e empacotar
.\mvnw clean package
# Executar testes
.\mvnw test
# Rodar a aplicação localmente
.\mvnw spring-boot:run
```

O que foi alterado
- `pom.xml`: garantido `java.version=17` (compatível com o pedido do professor).
- `Seguranca.java`: migrada configuração para o estilo moderno (`SecurityFilterChain`, `AuthenticationManager` e `DaoAuthenticationProvider`) para remover aviso de depreciação e manter comportamento JWT.
- `Cliente.java`: restaurados imports `javax.persistence.*` para compatibilidade com Spring Boot 2.7.

Notas
- O projeto usa JWT para autenticação; o segredo e tempo de expiração estão em `src/main/resources/application.properties`.
- Se desejar que a variável de ambiente `JAVA_HOME` seja definida globalmente (para todos os usuários), execute o comando abaixo em um PowerShell com privilégios de Administrador:
  ```powershell
  $jdkPath = 'C:\Program Files\Eclipse Adoptium\jdk-17.0.17.10-hotspot'
  [Environment]::SetEnvironmentVariable('JAVA_HOME', $jdkPath, 'Machine')
  ```

Se quiser, eu posso gerar um commit com essas mudanças ou manter tudo sem commit (como preferir).