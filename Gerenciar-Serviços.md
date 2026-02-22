Gerenciar Serviços

[Doc Serviços](https://learn.microsoft.com/pt-br/windows/win32/services/about-services) <br>
[Doc serviços do Windows 10](https://learn.microsoft.com/pt-br/windows/application-management/per-user-services-in-windows) <br>
[Doc Como instalar e desinstalar serviços Windows](https://learn.microsoft.com/pt-br/dotnet/framework/windows-services/how-to-install-and-uninstall-services) <br>

**Outros**

[How to start and stop services manually on Windows 10](https://www.windowscentral.com/how-start-and-stop-services-windows-10) <br>
[CRIANDO SERVIÇO NO WINDOWS - RÁPIDO E PRÁTICO](https://www.youtube.com/watch?v=0D6bm9L_cL8) <br>
[Como remover serviços no Windows](https://mastersiga.tomticket.com/kb/microsoft-windows/como-remover-servicos-no-windows) <br>
[Controlling of Services via SC, PsService, MMC Remotely](https://www.action1.com/blog/how-to-remote-control-of-services-via-sc-psservice-mmc/) <br>
[CMD Kill Process: How to Kill Process in Command Prompt](https://www.partitionwizard.com/partitionmanager/cmd-kill-process.html) <br>

**Comandos**

Deletar um serviço: <br>
sc delete Nome_do_serviço <br>

Limpar o cahce do serviço após deletalo  <br>
taskkill /F /IM mmc.exe  <br>

Criar um serviço <br>
[[O nome do serviço não pode conter espaços]]  <br>
sc create nome_do_servico binPath= "Caminho do executável" start=auto DisplayName= "Nome_de_exibicao"

Adicionar uma descrição <br>
sc description "nome_do_servico" "Descricao_do_servico"

Corrigir erro 1053 <br>

Aumentar o Timeout (Registro): Abra o regedit, navegue até HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control, crie um novo DWORD (32-bit) chamado  <br>ServicesPipeTimeout, defina-o como decimal e insira 60000 (milissegundos). <br>






