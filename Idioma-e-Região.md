**Idioma e Região**

- Forçar a troca de fuso horário desejado <br>

- Criar variável: <br> 
$tz = Get-TimeZone -ListAvailable | Out-Gridview -Outputmode Single <br>

- Chamar a váriavel. Em seguida escolha o fuso horário desejado <br>
Set-TimeZone -ID $tz.Id