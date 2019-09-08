## **Caso de uso 1**

1. ####  **Nome do caso de uso**

   Caso de Uso “Privacidade de Mapa”

2. #### **Resumo**

   O usuário torna seu mapa público/privado.

3. #### **Atores**

   Jovem Explorador

4. #### **Pré-condições**

5. #### **Fluxo**

   > 6.1. Básico

         1. Usuário acessa aplicativo
         2. Usuário acessa configurações.
         3. Usuário seleciona a opção de privacidade desejada para seu mapa.
         4. Aplicativo envia configuração para o servidor.

   >  6.2. Alternativo

   > 6.3. Exception



## **Caso de uso 2**

1. ####  **Nome do caso de uso**

   Caso de Uso “Exploração Simples”

2. #### **Resumo**

   O usuário se move pelo mapa e vai aparecendo no mapa a região explorada.

3. #### **Atores**

   Jovem Explorador

4. #### **Pré-condições**

   Estar com serviços de localização ligados.

   Aplicativo ter permissão para acessar serviços de localização

5. #### **Fluxo**

   > 6.1. Básico

         1. Usuário se movimenta e nova localização é capturada pelo celular.
         2. [Periodicamente] O aplicativo verifica que se localização mudou. [6.2]
         3. Aplicativo envia nova localização para o servidor.
         4. Aplicativo verifica se mapa mudou.
         5. Aplicativo libera a região explorada.

   > 6.2. Alternativo

         1. Aplicativo não envia dados para servidor.
         2. Aplicativo atualiza mapa e nada muda.

   > 6.3. Exception



## **Caso de uso 3**

1. ####  **Nome do caso de uso**

   Caso de Uso “Indicação de lugar”

2. #### **Resumo**

   O usuário estando em um lugar pouco explorado, mas muito belo, indica a localidade pelo aplicativo.

3. #### **Atores**

   Jovem Explorador

4. #### **Pré-condições**

   Estar logado no aplicativo, com serviço de localização ligado e estar no local a ser marcado.

5. #### **Fluxo**

   > 6.1. Básico

         1. O usuário abre o menu e escolhe a opção “indicar maravilha”.
         2. O usuário preenche os campos nome, descrição e informações úteis.
         3. O aplicativo envia sua sugestão para o servidor.
         4. Aplicativo atualiza o mapa pontuando melhor a região descoberta.

   > 6.2. Alternativo

   > 6.3. Exception



## **Caso de uso 4**

1. ####  **Nome do caso de uso**

   Caso de Uso “Acompanhar Mapa de Outro Usuário”

2. #### **Resumo**

   O usuário começa a seguir outro usuário.

3. #### **Atores**

   Jovem Sonhador

   Jovem Explorador

4. #### **Pré-condições**

5. #### **Fluxo**

   > 6.1. Básico

         1. Sonhador acessa aplicativo
         2. Sonhador faz busca  por outro Explorador. [6.2] [6.3]
         3. Sonhador acessa perfil de Explorador.
         4. Sonhador visualiza paga de Explorador.

   > 6.2. Alternativo

         1. Sonhador não acha Explorador.

   > 6.3. Exception

         1. Busca retorna erro.
         2. Sonhador recebe mensagem para tentar novamente mais tarde.