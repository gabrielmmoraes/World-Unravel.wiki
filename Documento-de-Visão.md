1. #### **Introdução**

   Projeto de criação de um aplicativo que almeja incentivar pessoas a explorarem novos lugares e paisagens. Uma aplicação gamificada para exploração com GPS. Há um mapa real do mundo inicialmente coberto por uma [nuvem](https://en.wikipedia.org/wiki/Fog_of_war). Assim que você explora o mundo real, o caminho no mapa vai sendo revelado, gerando pontos para o usuário e sua equipe.

2. #### **Visão Geral do Produto**

   > ##### 2.1. Oportunidade de negócio

   Tendo em vista o sucesso de alguns aplicativos como o Pokémon Go, que indiretamente incentivam os jogadores a sairem de casa, vemos como uma oportunidade a criação de um software que torne o ato de explorar novos lugares como sua principal forma de gamificação. Além disso, devido à grande presença de mídias sobre viagens em redes sociais, é possível que a aplicação tenha maior adesão no caso de incorporar elementos de redes sociais, como opção de compartilhar lugares que o usuário visitou com seus amigos, e poder postar fotos com a identificação de um ponto turístico presente no mapa da aplicação.

   > ##### 2.2. Descrição do Problema

   De forma geral as pessoas não tem um registro preciso de lugares em que elas já exploraram, no máximo lembram de pontos turísticos que já frequentaram, ou de lugares em que tiraram alguma foto que foi postada em uma rede social. Com isso existe uma dificuldade de quantificar o quanto a pessoa já explorou de forma a compartilhar com algum amigo, ou até mesmo de comparar com ele.
   
   Pensando nisso o aplicativo visa registrar para o usuário de forma precisa os lugares em que ele já visitou de acordo com os registros de GPS enviados ao sistema e, de acordo com a área explorada, atribuir uma pontuação a fim de gamificar a aplicação.
   
   Desta forma o aplicativo servirá como um mapa de regiões que a pessoa já explorou que também permite interação com outros usuários na forma de uma competição que poderá ser feita individualmente ou em grupo.

   > ##### 2.3. Perspectiva de Produto

   O produto fará a agregação com o Google Maps, criando uma camada gráfica no topo do mapa.

   > ##### 2.4.  Sumário das capacidades

   O aplicativo irá permitir que usuários registrem suas experiências de forma automática e lúdica. Permitirá também a troca de experiências com outras pessoas, além de explorar uma região juntamente com outros usuários.

   > ##### 2.5. Licença e Instalação

   Livre e gratuita. Instalação será feita pela Play Store (loja de aplicativos de dispositivos Android).

3. #### **Usuários**

   * Usuário explorador - que gosta de viajar e conhecer novos lugares;
   * Usuário que participa de redes sociais ativamente - gosta de compartilhar suas experiências com seus amigos pela internet e de conhecer novas pessoas.
   * Usuário competitivo - que gosta de desafios e de competir com outras pessoas.

4. #### **Requisitos Funcionais**

   Cada usuário terá uma conta.

   O usuário poderá visualizar o mapa, porém apenas as áreas exploradas serão visíveis. 

   O usuário poderá escolher o nível de dificuldade dentre as opções dadas pela aplicação. 

   O tamanho da área revelada será de acordo com a dificuldade escolhida pelo usuário.

   Haverá um sistema de pontuação e um ranqueamento de usuários, criando uma competição.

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