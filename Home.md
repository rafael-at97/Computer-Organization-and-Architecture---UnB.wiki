Página onde serão documentados os desafios encontrados e soluções propostas ao longo do desenvolvimento do projeto.

Listagem em tópicos do que deve ser feito:
**1.** Tomar como entrada do programa o nome de um arquivo texto (.txt);

**2.** Comprimir os dados desse arquivo utilizando o método LZ78, para isto será necessário:
	**1.** Criação de um dicionário para as sequências de caracteres observadas ao longo do texto;
	**2.** Utilizar um buffer onde serão concatenados os caracteres de leitura do arquivo de entrada;
	**3.** Comparar as strings do buffer com as do dicionário;
	**4.** Escrita das strings que representam as sequencias do arquivo de entrada;
**3.** Escrever o dicionário em um arquivo de saída;
**4.** Escrever o texto comprimido em outro arquivo de saída;
**5.** Tomar como entrada de outro programa o nome de um arquivo comprimido (.lzw);
**6.** Tomar como segunda entrada o arquivo que contém o dicionário;
**7.** Descodificar o arquivo comprimido e escrevê-lo em um arquivo texto de saída;

Aqui são listadas as ideias para a solução de cada tópico:

# **1.**:
	**1.** Para receber um arquivo da linha de comando é utilizado um syscall de valor ...
