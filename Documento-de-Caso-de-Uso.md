## Caso de uso 1

1. #### **Nome do caso de uso**

   Visualizar progresso

2. #### **Resumo**

   O usuário visualiza seu progresso no jogo a partir do mapa.

3. #### **Atores**

   Usuário

   Sistema

4. #### **Pré-condições**

   Usuário deve estar autenticado.

5. #### **Fluxo**

   > 5.1. Básico

   ```
     1. Usuário acessa a página principal do sistema;
     2. O sistema renderiza o mapa de acordo com o progresso do usuário;
     3. O sistema informa ao usuário sua pontuação.
   ```

   > 5.2. Alternativo

   > 5.3. Exception



## Caso de uso 2

1. #### **Nome do caso de uso**

   Visualizar progresso do grupo.

2. #### **Resumo**

   O usuário visualiza o progresso do seu grupo.

3. #### **Atores**

   Usuário

   Sistema

4. #### **Pré-condições**

   Usuário deve estar autenticado.

   Usuário deve fazer parte de um grupo.

5. #### **Fluxo**

   > 5.1. Básico

   ```
     1. Usuário acessa a página de grupos do sistema;
     2. O sistema disponibiliza informações sobre o progresso do grupo, além de mostrar membros e demais estatísticas;
     3. O sistema disponibiliza uma opção para renderizar o mapa de acordo com as áreas exploradas pelo grupo.
   ```

   > 5.2. Alternativo

   > 5.3. Exception



## Caso de uso 3

1. #### **Nome do caso de uso**

   Visualizar placar de líderes (*leaderboards*)

2. #### **Resumo**

   O usuário visualiza uma tabela com os jogadores com maior pontuação

3. #### **Atores**

   Usuário

   Sistema

4. #### **Pré-condições**

5. #### **Fluxo**

   > 5.1. Básico

   ```
     1. O usuário acessa a página de leaderboards do sistema;
     2. O sistema disponibiliza uma tabela com os usuários de maior pontuação, junto a algumas informações dos usuários filtrados (grupo, pontuação, link para perfil, posição na leaderboard);
     3. O sistema disponibiliza uma opção para pesquisar por um usuário em específico.
   ```

   > 5.2. Alternativo

   > 5.3. Exception



## Caso de uso 4

1. #### **Nome do caso de uso**

   Procurar por outros usuários

2. #### **Resumo**

   O usuário pesquisa por demais usuários a fim de visualizar seu progresso.

3. #### **Atores**

   Usuário

   Sistema

4. #### **Pré-condições**

5. #### **Fluxo**

   > 5.1. Básico

   ```
     1. Usuário acessa qualquer página do sistema/página de busca por usuários
     2. O sistema disponibiliza a página de perfil do usuário que foi pesquisado. Dentro da página encontram-se informações sobre o usuário, além de seu progresso no jogo. [5.2.1]
     3. O sistema disponibiliza a opção de visualizar o mapa do usuário [5.2.2]
   ```

   > 5.2. Alternativo

   ```
     1. Opções extras caso o usuário esteja autenticado:
     	1.1. No caso do usuário estar autenticado, disponibilizar ações extras como bloquear; adicionar como amigo; ou seguir.
     2. Usuário pesquisado não permite visualização de seu mapa [US5]
     	2.1. No caso do usuário pesquisado não ter configurado seu mapa para acesso público, a opção de visualizar mapa não é disponibilizada. [US5]
   ```

   > 5.3. Exception

   

## Caso de uso 5

1. #### **Nome do caso de uso**

   Privacidade de Mapa

2. #### **Resumo**

   O usuário torna seu mapa público/privado.

3. #### **Atores**

   Usuário

   Sistema

4. #### **Pré-condições**

5. #### **Fluxo**

   > 5.1. Básico

   ```
     1. Usuário acessa aplicativo
     2. Usuário acessa configurações.
     3. Usuário seleciona a opção de privacidade desejada para seu mapa.
     4. Aplicativo envia configuração para o servidor.
   ```

   > 5.2. Alternativo

   > 5.3. Exception



## **Caso de uso 6**

1. #### **Nome do caso deuso**

   Exploração Simples

2. #### **Resumo**

   O usuário se move e o mapa do sistema vai revelando a área explorada.

3. #### **Atores**

   Usuário

   Sistema

4. #### **Pré-condições**

   Usuário estar autenticado

   Estar com serviços de localização ligados.

   Aplicativo ter permissão para acessar serviços de localização

5. #### **Fluxo**

   > 5.1. Básico

   ```
     1. Usuário se movimenta e nova localização é capturada pelo celular.
     2. [Periodicamente] O aplicativo verifica que se localização mudou. [5.3.1]
     3. Aplicativo envia nova localização para o servidor.
     4. Aplicativo verifica se mapa mudou.
     5. Aplicativo libera a região explorada.
   ```

   > 5.2. Alternativo

   ```
     1. Sem conexão com a internet:
     	1.1. Aplicativo não envia dados para servidor.
     	1.2. Aplicativo atualiza mapa e nada muda.
   ```

   > 5.3. Exception

   ```
     1. Sem conexão com a internet:
     	1.1. Aplicativo não envia dados para servidor.
     	1.2. Aplicativo atualiza mapa e nada muda.
   ```



## **Caso de uso 7**

1. #### **Nome do caso de uso**

   Indicação de lugar

2. #### **Resumo**

   O usuário estando em um lugar pouco explorado, mas muito belo, indica a localidade pelo aplicativo.

3. #### **Atores**

   Usuário

   Sistema

4. #### **Pré-condições**

   Estar logado no aplicativo, com serviço de localização ligado e estar no local a ser marcado.

5. #### **Fluxo**

   > 5.1. Básico

   ```
     1. O usuário abre o menu e escolhe a opção “indicar maravilha”.
     2. O usuário preenche os campos nome, descrição e informações úteis.
     3. O aplicativo envia sua sugestão para o servidor.
     4. Aplicativo atualiza o mapa pontuando melhor a região descoberta.
   ```

   > 5.2. Alternativo

   > 5.3. Exception