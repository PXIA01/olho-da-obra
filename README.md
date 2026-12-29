# Olho da Obra — protótipo

Fiscal de obra pela foto do celular: foto diária do mesmo ângulo, comparação com ontem, alerta de obra parada e de material, e relatório para o dono.

## O que faz
- Cadastro simples da obra, salvo no aparelho (localStorage)
- Foto guiada pela câmera traseira, com moldura de enquadramento e a foto de ontem transparente para alinhar; ou envio da galeria
- Linha do tempo de fotos por dia, com estoque de cimento/ferro e checklist de segurança por foto
- Modo demonstração: obra desenhada em 7 dias (terreno → fundação → paredes → laje → reboco → pintura), com botões "simular dia seguinte" e "simular dia parado"
- Comparação antes/depois com controle deslizante
- Análise real de diferença de pixels entre duas fotos, com percentual que mudou, interpretação simples e mapa de diferença
- Alertas automáticos: obra parada há 2 dias, sem foto hoje, material diminuindo sem avanço, checklist de segurança incompleto, entrega divergente
- Registro de entrega de material (comprado × chegou, foto opcional) com divergência apontada
- Relatório semanal pronto para copiar e colar no WhatsApp do dono
- KPIs: dias acompanhados, avanço estimado, alertas abertos, entregas conferidas

## Como testar
Abra o `index.html` no navegador. A demonstração carrega sozinha na primeira vez. Para a câmera funcionar no celular, a página precisa estar em HTTPS (ou localhost) — por isso o próximo passo é publicar, por exemplo na Vercel.

## Limitações honestas
- Protótipo: a comparação é por diferença de imagem (pixels que mudaram). Não reconhece objetos, não sabe o que é parede ou cimento e não substitui engenheiro ou fiscal.
- Foto de ângulo, luz ou horário diferentes gera diferença falsa; o enquadramento guiado reduz, mas não elimina.
- O avanço estimado é uma estimativa a partir das fotos, não medição de obra.
- Tudo fica salvo só no aparelho (localStorage); nada vai para servidor, e limpar os dados do navegador apaga o histórico.
