1. #### **Introdução**

   Projeto de criação de um aplicativo que almeja incentivar pessoas a explorarem lugares e  paisagens nunca antes vistas. Uma aplicação gamificada para exploração com GPS. Há uma mapa real do mundo inicialmente coberto por uma [nuvem](https://en.wikipedia.org/wiki/Fog_of_war). Assim que você explora o mundo real, o caminho no mapa vai sendo revelado, gerando pontos para o usuário e sua equipe.

2. #### **Visão Geral do Produto**

   > ##### 2.1. Descrição do Problema

   Pessoas que gostam de viajar e explorar o mundo e têm dificuldade de registrar suas realizações e compartilhar com outras pessoas. 

   > ##### 2.2. Perspectiva de Produto

   O produto fará a agregação com o Google Maps, criando uma camada gráfica no topo do mapa.

   > ##### 2.3.  Sumário das capacidades

   O aplicativo irá permitir que usuários registrem suas experiências de forma automática e lúdica. Permitirá também a troca de experiências com outras pessoas, além de explorar uma região juntamente com outros usuários.

   > ##### 2.4. Licença e Instalação

   Livre e gratuita. Instalação será feita pela Play Store (loja de aplicativos de dispositivos Android).

3. #### **Usuários**

   Jovem Explorador - que gosta de viajar e compartilhar suas viagens;

   Jovem Sonhador - que sonha em viajar e quer seguir pessoas.

4. #### **Requisitos Funcionais**

   Cada usuário terá uma conta.

   O usuário poderá visualizar o mapa, porém apenas as áreas exploradas serão visíveis. 

   O usuário poderá escolher o nível de dificuldade dentre as opções dadas pela aplicação. 

   O tamanho da área revelada será de acordo com a dificuldade escolhida pelo usuário.

   Haverá um sistema de pontuação e um ranqueamento de usuários, criando uma  competição. 

   Pontos turísticos valem mais pontos.

   O usuário pode indicar novos lugares que valem a pena visitar e são ignorados ou desconhecidos.

   Será possível criar equipes para se ajudarem na exploração. 

   Para equipes o mapa e as áreas exploradas serão compartilhados.

   A versão web para desktop terá as mesmas funcionalidades do aplicativo de celular, tirando o envio de dados GPS.

   Ambas as aplicações (desktop e mobile) utilizarão uma mesma API, responsável pela comunicação com o repositório.

5. #### **Requisitos Não Funcionais**

   A localização de GPS será feita por um aplicativo de celular.

   O aplicativo de celular enviará seus dados de localização para um servidor/repositório.

6. #### **Delimitações**

   Perda de sinal de GPS;

   Perda de sinal de Internet;

   Delimitações de recursos computacionais:
   
   - ​	Capacidade limitada de armazenamento no banco;
   
   - ​	Capacidade limitada de processamento no servidor;