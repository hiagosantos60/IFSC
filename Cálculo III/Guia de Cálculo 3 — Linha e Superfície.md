Índice

1. [Como usar e cronograma](#comeco)
2. [Correções no caderno](#correcoes)

Prova 1 · qua 25/11 · Linha

1. [1. Linha: campo escalar](#linha-escalar)
2. [2. Linha: campo vetorial](#linha-vetorial)
3. [3. TFPIL e conservativos](#tfpil)
4. [4. Teorema de Green](#green)

Prova 2 · qui 26/11 · Superfície

1. [5. Parametrização](#parametrizacao)
2. [6. Vetor normal](#normal)
3. [7. Superfície: escalar e área](#sup-escalar)
4. [8. Superfície: fluxo](#fluxo)
5. [9. Divergência (Gauss)](#gauss)
6. [10. Stokes](#stokes)

1. [Formulário final](#formulario)

# Cálculo 3: integrais de linha e de superfície

Guia de estudo montado a partir das suas anotações (24/09 a 05/11) e das listas da professora. A teoria aparece em azul, os exemplos resolvidos em vermelho e os exercícios com resolução escondida para você tentar antes.

0 de 0 exercícios feitos

### Como usar

1. Leia a teoria e refaça o exemplo no papel sem olhar.
2. Tente cada exercício sozinho. Só abra a resolução depois de ter um resultado.
3. Marque "feito" quando acertar. A marcação fica salva neste navegador.

### Cronograma até as provas

| Dia | Assunto | Tempo |
| --- | --- | --- |
| Sex 20 | Seções 1 e 2 (linha escalar e vetorial) | \~1h30 |
| Sáb 21 | Seção 3 (TFPIL) e teoria da Seção 4 (Green) | \~4h |
| Dom 22 | Exercícios de Green; Seções 5 e 6 (parametrização e normal) | \~4h |
| Seg 23 | Seção 7 (superfície escalar e área) | \~2h |
| Ter 24 | Seções 8, 9 e 10; à noite, simulado de linha | \~2h30 |
| Qua 25 | **Prova de linha**; à noite, revisão de superfície | \~2h |
| Qui 26 | **Prova de superfície**; antes, revise só o formulário | — |

Qual método usar

- Curva fechada no plano → **Green**.
- \\(\\rot\\vec F=\\vec 0\\) → **TFPIL**: potencial nas pontas; curva fechada dá 0.
- Superfície fechada + fluxo → **Gauss**: \\(\\iiint \\dvg\\vec F\\,dV\\).
- Curva fechada no espaço → **Stokes**: \\(\\iint \\rot\\vec F\\cdot\\vec n\\,dS\\).
- Nenhum teorema se aplica → parametrize e use a definição.

## Correções no caderno

Revise estes pontos antes de estudar pelo caderno.

Corrija

1. **Cubo (15/10), faces superior e frontal:** as duas dão **2**. Na face superior, \\(\\int_0^1(x+y+1)\\,dx=y+\\tfrac32\\), e \\(\\int_0^1\\big(y+\\tfrac32\\big)dy=2\\). Na frontal, \\(\\int_0^1\\!\\int_0^1(1+y+z)\\,dy\\,dz=1+\\tfrac12+\\tfrac12=2\\). (Na mensagem anterior eu escrevi 3 para a face superior; o certo é 2.)
2. **Esfera (08/10), ponto \\((0,0,-4)\\):** o parâmetro é \\(v=-\\tfrac{\\pi}{2}\\), porque \\(v\\in\[-\\tfrac\\pi2,\\tfrac\\pi2\]\\). O valor \\(3\\pi/2\\) está fora do intervalo. Nos polos, \\(u\\) pode ser qualquer valor.
3. **Plano no 1º octante (08/10):** a região é \\(0\\le y\\le 1-x\\), e não \\(x-1\\).
4. **Poligonal AMB (01/10):** no trecho AM, \\(u(M)-u(A)=(-\\cos1)-(-1)=1-\\cos1\\). O resultado final \\(-15-\\cos2\\) está certo, mas a conta intermediária tinha um sinal trocado.
5. **Área do plano (21/10):** para calcular área, integre apenas \\(|\\vec n|\\). Na primeira tentativa você integrou \\(z\\cdot|\\vec n|\\).
6. **Área, Ex. 3 (22/10):** a primitiva de \\(\\sqrt u\\) é \\(\\tfrac23u^{3/2}\\). O resultado é \\(\\tfrac{\\pi}{6}(37\\sqrt{37}-17\\sqrt{17})\\).
7. **Green 2 e 5 (02/10):** ficaram incompletos. As resoluções estão na Seção 4.

## 1Integral de linha de campo escalar

PDF "Integrais de linha" · prova de 25/11

Teoria

Seja \\(C\\) uma curva suave dada por \\(\\vec r(t)=(x(t),y(t),z(t))\\), com \\(a\\le t\\le b\\), e seja \\(f\\) um campo escalar contínuo sobre \\(C\\). O elemento de comprimento de arco é \\(ds=|\\vec r\\,'(t)|\\,dt\\), e então

\\\[\\int_C f(x,y,z)\\,ds=\\int_a^b f\\big(\\vec r(t)\\big)\\,|\\vec r\\,'(t)|\\,dt .\\\]

Se \\(f=1\\), a integral dá o comprimento de \\(C\\). Se \\(f\\) for uma densidade, dá a massa do fio. Com \\(ds\\), a orientação da curva não altera o resultado.

**Integrais em relação a \\(x\\), \\(y\\) ou \\(z\\):** use \\(dx=x'(t)\\,dt\\), \\(dy=y'(t)\\,dt\\) e \\(dz=z'(t)\\,dt\\). Nesse caso, inverter a orientação troca o sinal.

**Curva por partes:** \\(C=C_1\\cup C_2\\cup\\dots\\) ⇒ \\(\\int_C=\\int\_{C_1}+\\int\_{C_2}+\\dots\\), parametrizando cada trecho separadamente.

Parametrizações que mais aparecem

| Segmento de \\(P_0\\) a \\(P_1\\) | \\(\\vec r(t)=P_0+t\\,(P_1-P_0),\\ 0\\le t\\le1\\) |
| --- | --- |
| Circunferência de raio \\(a\\) | \\(\\vec r(t)=(a\\cos t,\\ a\\sen t),\\ \|\\vec r\\,'\|=a\\) |
| Gráfico \\(y=g(x)\\) | \\(\\vec r(x)=(x,\\ g(x)),\\ dy=g'(x)\\,dx\\) |
| Hélice | \\(\\vec r(t)=(\\cos t,\\ \\sen t,\\ t),\\ \|\\vec r\\,'\|=\\sqrt2\\) |

Para achar o intervalo de \\(t\\), substitua os pontos inicial e final na parametrização.

Exemplo 1.1

Calcule \\(\\displaystyle\\int_C (2+x^2y)\\,ds\\), sendo \\(C\\) a metade superior de \\(x^2+y^2=1\\).

\\(\\vec r(t)=(\\cos t,\\sen t)\\), \\(0\\le t\\le\\pi\\), \\(|\\vec r\\,'(t)|=\\sqrt{\\sen^2t+\\cos^2t}=1\\).

\\\[\\int_0^{\\pi}\\big(2+\\cos^2t\\,\\sen t\\big)\\,dt=2\\pi+\\Big\[-\\tfrac{\\cos^3t}{3}\\Big\]\_0^{\\pi}=2\\pi+\\tfrac23 .\\\]

Na segunda parcela, use a substituição \\(u=\\cos t\\), \\(du=-\\sen t\\,dt\\).

Exemplo 1.2 · campo escalar no espaço

\\(\\displaystyle\\int_C y\\sen z\\,ds\\), onde \\(C\\) é a hélice \\(x=\\cos t,\\ y=\\sen t,\\ z=t\\), \\(0\\le t\\le2\\pi\\).

\\(\\vec r\\,'(t)=(-\\sen t,\\cos t,1)\\Rightarrow|\\vec r\\,'|=\\sqrt2\\). Sobre a curva, \\(f=\\sen t\\cdot\\sen t=\\sen^2t\\).

\\\[\\sqrt2\\int_0^{2\\pi}\\sen^2t\\,dt=\\sqrt2\\int_0^{2\\pi}\\frac{1-\\cos2t}{2}\\,dt=\\sqrt2\\,\\pi .\\\]

### Exercícios

**1.1** \\(\\displaystyle\\int_C(2x+y^2)\\,ds\\), sendo \\(C\\) o segmento de \\(y=2x\\) da origem até \\((2,4)\\).

[ ] feito

Ver resolução

\\(\\vec r(t)=(t,2t)\\), \\(0\\le t\\le2\\); \\(\\vec r\\,'=(1,2)\\), \\(|\\vec r\\,'|=\\sqrt5\\). Sobre a curva, \\(f=2t+4t^2\\).

\\\[\\sqrt5\\int_0^2(2t+4t^2)\\,dt=\\sqrt5\\Big(4+\\tfrac{32}{3}\\Big)=\\frac{44\\sqrt5}{3}.\\\] \\(\\dfrac{44\\sqrt5}{3}\\)

**1.2** \\(\\displaystyle\\int_C x\\,y^4\\,ds\\), sendo \\(C\\) a metade direita de \\(x^2+y^2=16\\).

[ ] feito

Ver resolução

\\(\\vec r(t)=(4\\cos t,4\\sen t)\\), \\(-\\tfrac\\pi2\\le t\\le\\tfrac\\pi2\\), \\(|\\vec r\\,'|=4\\).

\\\[\\int\_{-\\pi/2}^{\\pi/2}4\\cos t\\,(4\\sen t)^4\\cdot4\\,dt=4096\\int\_{-\\pi/2}^{\\pi/2}\\sen^4t\\cos t\\,dt=4096\\Big\[\\tfrac{\\sen^5t}{5}\\Big\]\_{-\\pi/2}^{\\pi/2}=\\frac{8192}{5}.\\\] \\(\\dfrac{8192}{5}\\)

**1.3** \\(\\displaystyle\\int_C y^2\\,dx-x^2\\,dy\\), sendo \\(C\\) o arco de \\(y=x^2\\) de \\((0,0)\\) a \\((1,1)\\) seguido do segmento horizontal de \\((1,1)\\) a \\((3,1)\\).

[ ] feito

Ver resolução

\\(C_1\\): \\(x=x,\\ y=x^2,\\ dy=2x\\,dx\\), \\(0\\le x\\le1\\): \\(\\int_0^1(x^4-2x^3)\\,dx=\\tfrac15-\\tfrac12=-\\tfrac3{10}\\).

\\(C_2\\): \\(y=1,\\ dy=0\\), \\(1\\le x\\le3\\): \\(\\int_1^3 1\\,dx=2\\).

\\(-\\tfrac{3}{10}+2=\\tfrac{17}{10}\\)

**1.4** \\(\\displaystyle\\int_C xy\\,dx+x^2\\,dy\\), com \\(C\\): \\(y=x^3\\), \\(-1\\le x\\le2\\).

[ ] feito

Ver resolução

\\(dy=3x^2dx\\): \\(\\displaystyle\\int\_{-1}^{2}\\big(x\\cdot x^3+x^2\\cdot3x^2\\big)dx=\\int\_{-1}^2 4x^4\\,dx=\\tfrac45(32+1)\\).

\\(\\dfrac{132}{5}\\)

**1.5** \\(\\displaystyle\\int_C x\\sqrt y\\,dx+2y\\sqrt x\\,dy\\), sendo \\(C\\) o menor arco de \\(x^2+y^2=1\\) de \\((1,0)\\) a \\((0,1)\\) seguido do segmento de \\((0,1)\\) a \\((4,3)\\).

[ ] feito

Ver resolução

\\(C_1\\): \\(x=\\cos t,\\ y=\\sen t\\), \\(0\\le t\\le\\tfrac\\pi2\\).

\\\[\\int_0^{\\pi/2}\\!\\big(-\\cos t\\,\\sen^{3/2}t+2\\sen t\\cos^{3/2}t\\big)dt=-\\tfrac25+\\tfrac45=\\tfrac25.\\\]

\\(C_2\\): \\(x=4t,\\ y=1+2t\\), \\(0\\le t\\le1\\), \\(dx=4dt,\\ dy=2dt\\).

\\\[\\int_0^1\\!\\Big(16t\\sqrt{1+2t}+8(1+2t)\\sqrt t\\Big)dt=\\Big(\\tfrac{32\\sqrt3}{5}+\\tfrac{16}{15}\\Big)+\\tfrac{176}{15}.\\\]

Na primeira parcela, use \\(u=1+2t\\).

\\(\\tfrac25+\\tfrac{192}{15}+\\tfrac{32\\sqrt3}{5}=\\dfrac{66+32\\sqrt3}{5}\\)

## 2Integral de linha de campo vetorial

Caderno · 24/09 · prova de 25/11

Teoria

Seja \\(C\\) uma curva suave dada por \\(\\vec r(t)\\), \\(t\\in\[a,b\]\\), e \\(\\vec F=(P,Q,R)\\) um campo vetorial definido e limitado sobre \\(C\\). A integral curvilínea de \\(\\vec F\\) ao longo de \\(C\\) é

\\\[\\int_C\\vec F\\cdot d\\vec r=\\int_a^b\\vec F\\big(\\vec r(t)\\big)\\cdot\\vec r\\,'(t)\\,dt=\\int_C P\\,dx+Q\\,dy+R\\,dz .\\\]

O "·" é produto escalar, então o integrando é um número. Fisicamente, a integral é o trabalho de \\(\\vec F\\) ao longo de \\(C\\).

**Aqui a orientação importa:** \\(\\int\_{-C}\\vec F\\cdot d\\vec r=-\\int_C\\vec F\\cdot d\\vec r\\).

Roteiro

1. Parametrize \\(C\\) e ache o intervalo de \\(t\\).
2. Substitua: \\(\\vec F(\\vec r(t))\\).
3. Derive: \\(\\vec r\\,'(t)\\).
4. Faça o produto escalar e integre em \\(t\\).

Exemplo 2.1 · caderno 24/09

\\(\\vec F(x,y)=xy\\,\\vec i+3y^2\\,\\vec j\\), \\(\\vec r(t)=11t^4\\,\\vec i+t^3\\,\\vec j\\), \\(0\\le t\\le1\\).

\\(\\vec r\\,'(t)=(44t^3,\\,3t^2)\\) e \\(\\vec F(\\vec r(t))=(11t^4\\cdot t^3,\\ 3(t^3)^2)=(11t^7,\\ 3t^6)\\).

\\\[\\int_0^1(11t^7,3t^6)\\cdot(44t^3,3t^2)\\,dt=\\int_0^1(484\\,t^{10}+9t^8)\\,dt=44+1=45 .\\\]

### Exercícios

**2.1** \\(\\displaystyle\\int_C\\vec F\\cdot d\\vec r\\), com \\(\\vec F=(xy,\\ yz,\\ zx)\\) e \\(\\vec r(t)=(t,t^2,t^3)\\), \\(0\\le t\\le1\\).

[ ] feito

Ver resolução

\\(\\vec F(\\vec r(t))=(t^3,t^5,t^4)\\), \\(\\vec r\\,'=(1,2t,3t^2)\\).

\\\[\\int_0^1(t^3+2t^6+3t^6)\\,dt=\\tfrac14+\\tfrac57=\\tfrac{27}{28}.\\\] \\(\\dfrac{27}{28}\\)

**2.2** \\(\\displaystyle\\int_C y\\,dx+z\\,dy+x\\,dz\\), com \\(x=t,\\ y=t^2,\\ z=t^3\\), \\(0\\le t\\le1\\).

[ ] feito

Ver resolução

\\(dx=dt,\\ dy=2t\\,dt,\\ dz=3t^2dt\\):

\\\[\\int_0^1(t^2+2t^4+3t^3)\\,dt=\\tfrac13+\\tfrac25+\\tfrac34=\\tfrac{89}{60}.\\\] \\(\\dfrac{89}{60}\\)

**2.3** \\(\\displaystyle\\int_C y\\,dx+x\\,dy\\), com \\(\\vec r(t)=t\\,\\vec i+t^2\\,\\vec j\\), \\(0\\le t\\le1\\).

[ ] feito

Ver resolução

\\(\\int_0^1(t^2+t\\cdot2t)\\,dt=\\int_0^1 3t^2\\,dt=1\\). Para conferir: o campo é \\(\\nabla(xy)\\), então dá \\(1\\cdot1-0=1\\) (Seção 3).

\\(1\\)

**2.4** \\(\\displaystyle\\int_C(x^2+xy)\\,dx+(x^2-xy)\\,dy\\), sendo \\(C\\) a reta \\(y=x\\) de \\((0,0)\\) a \\((2,2)\\).

[ ] feito

Ver resolução

Com \\(y=x\\), temos \\(dy=dx\\). O primeiro termo vira \\(2x^2\\,dx\\) e o segundo se anula: \\(\\int_0^2 2x^2\\,dx=\\tfrac{16}{3}\\).

\\(\\dfrac{16}{3}\\)

## 3Teorema Fundamental para Integrais de Linha (TFPIL)

Caderno · 30/09, 01/10 e 07/10 · prova de 25/11

Teorema

Seja \\(C\\) uma curva suave dada por \\(\\vec r(t)\\), \\(a\\le t\\le b\\), e \\(f\\) uma função diferenciável de duas ou três variáveis com \\(\\nabla f\\) contínuo em \\(C\\). Então

\\\[\\int_C\\nabla f\\cdot d\\vec r=f\\big(\\vec r(b)\\big)-f\\big(\\vec r(a)\\big).\\\]

Ou seja: se o campo do integrando é **conservativo** (\\(\\vec F=\\nabla f\\)), basta encontrar a **função potencial** \\(f\\) e aplicá-la nas extremidades de \\(C\\).

Como saber se é conservativo

Calcule o rotacional:

\\\[\\rot\\vec F=\\nabla\\times\\vec F=\\begin{vmatrix}\\vec i&\\vec j&\\vec k\\\\ \\partial_x&\\partial_y&\\partial_z\\\\ P&Q&R\\end{vmatrix}=\\Big(R_y-Q_z,\\ P_z-R_x,\\ Q_x-P_y\\Big).\\\]

Se \\(\\rot\\vec F=\\vec 0\\) em todo o espaço, \\(\\vec F\\) é conservativo. No plano, o teste é \\(\\dfrac{\\partial Q}{\\partial x}=\\dfrac{\\partial P}{\\partial y}\\).

Consequências

**Independência do caminho:** se \\(\\vec F=\\nabla f\\), então \\(\\int\_{C_1}\\vec F\\cdot d\\vec r=\\int\_{C_2}\\vec F\\cdot d\\vec r=\\int\_{C_3}\\vec F\\cdot d\\vec r\\) para quaisquer caminhos com as mesmas extremidades.

**Curva fechada:** se a integral é independente do caminho e \\(C\\) é fechada, \\(\\oint_C\\vec F\\cdot d\\vec r=0\\).

Roteiro para achar o potencial

1. Imponha \\(\\nabla u=\\vec F\\): \\(u_x=P,\\ u_y=Q,\\ u_z=R\\).
2. Integre \\(u_x\\) em \\(x\\): \\(u=\\int P\\,dx+g(y,z)\\).
3. Derive em \\(y\\), iguale a \\(Q\\) e descubra \\(g(y,z)\\), a menos de uma função \\(h(z)\\).
4. Derive em \\(z\\), iguale a \\(R\\) e descubra \\(h(z)\\).
5. Calcule \\(u(B)-u(A)\\).

Exemplo 3.1 · caderno 30/09

\\(\\displaystyle\\int_C\\vec F\\cdot d\\vec r\\), com \\(\\vec F=(y^2z^3,\\ 2xyz^3,\\ 3xy^2z^2)\\) e \\(C\\) dada por \\(\\vec r(t)=(t,t^2,t^3)\\), ligando \\((0,0,0)\\) a \\((1,1,1)\\).

**a) Pela definição:** \\(\\vec F(\\vec r(t))=(t^{13},\\,2t^{12},\\,3t^{11})\\), \\(\\vec r\\,'=(1,2t,3t^2)\\).

\\\[\\int_0^1(t^{13}+4t^{13}+9t^{13})\\,dt=\\int_0^1 14t^{13}\\,dt=1 .\\\]

**b) Pelo TFPIL:** \\(\\rot\\vec F=(6xyz^2-6xyz^2,\\ 3y^2z^2-3y^2z^2,\\ 2yz^3-2yz^3)=\\vec0\\), então o campo é conservativo.

\\(u=\\int y^2z^3\\,dx=xy^2z^3+g(y,z)\\). Derivando em \\(y\\): \\(2xyz^3+g_y=2xyz^3\\Rightarrow g=h(z)\\). Derivando em \\(z\\): \\(3xy^2z^2+h'=3xy^2z^2\\Rightarrow h=c\\).

\\\[u=xy^2z^3\\ \\Rightarrow\\ \\int_C\\vec F\\cdot d\\vec r=u(1,1,1)-u(0,0,0)=1 .\\\]

Exemplo 3.2 · caderno 30/09 e 01/10

\\(\\displaystyle\\int_C\\sen x\\,dx-2yz\\,dy-y^2\\,dz\\) de \\(A(0,2,0)\\) a \\(B(2,2,4)\\), por (a) a parábola \\(z=x^2\\) no plano \\(y=2\\); (b) a poligonal \\(AMB\\) com \\(M(1,0,0)\\); (c) qualquer outro caminho.

\\(\\rot\\vec F=(-2y-(-2y),\\ 0,\\ 0)=\\vec0\\), então é conservativo. Pelo roteiro, \\(u=-\\cos x-y^2z\\).

\\\[\\int_C=u(B)-u(A)=(-\\cos2-16)-(-1)=-15-\\cos2 .\\\]

(b) \\(AM\\): \\(u(M)-u(A)=-\\cos1+1\\). \\(MB\\): \\(u(B)-u(M)=-\\cos2-16+\\cos1\\). Somando, \\(-15-\\cos2\\).

(c) O mesmo valor, porque a integral é independente do caminho.

Exemplo 3.3 · caderno 07/10 · curva fechada

\\(\\vec F=(yz+3)\\vec i+(xz-5)\\vec j+(xy+2z)\\vec k\\), sendo \\(C\\) o caminho formado pelos segmentos \\((0,0,1)\\to(0,1,1)\\to(1,1,1)\\to(1,0,1)\\to(0,0,1)\\).

\\(\\rot\\vec F=(x-x,\\ y-y,\\ z-z)=\\vec0\\) e \\(C\\) é fechada e suave por partes, então \\(\\oint_C\\vec F\\cdot d\\vec r=0\\).

### Exercícios

**3.1** Refaça o Exemplo 3.2(a) **pela definição**, parametrizando a parábola.

[ ] feito

Ver resolução

\\(\\vec r(t)=(t,2,t^2)\\), \\(0\\le t\\le2\\): \\(dx=dt,\\ dy=0,\\ dz=2t\\,dt\\).

\\\[\\int_0^2\\big(\\sen t-4\\cdot2t\\big)dt=\[-\\cos t\]\_0^2-\[4t^2\]\_0^2=1-\\cos2-16 .\\\] \\(-15-\\cos2\\)

**3.2** (Extra) Mostre que \\(\\vec F=(2xy+z^2,\\ x^2,\\ 2xz)\\) é conservativo e calcule \\(\\int_C\\vec F\\cdot d\\vec r\\) de \\((1,0,2)\\) a \\((2,1,1)\\).

[ ] feito

Ver resolução

\\(\\rot\\vec F=(0-0,\\ 2z-2z,\\ 2x-2x)=\\vec0\\). O potencial é \\(u=x^2y+xz^2\\).

\\(u(2,1,1)-u(1,0,2)=(4+2)-(0+4)\\).

\\(2\\)

**3.3** (Conceitual) Pode-se usar o TFPIL para \\(\\vec F=(y,-x,0)\\)?

[ ] feito

Ver resolução

\\(\\rot\\vec F=(0,0,-1-1)=(0,0,-2)\\neq\\vec0\\). Não é conservativo, então a integral depende do caminho e é preciso usar a definição (ou Green/Stokes se a curva for fechada).

Não

## 4Teorema de Green

Caderno · 01/10 e 02/10 · Lista "Teorema de Green" · prova de 25/11

Teorema

Seja \\(C\\) uma curva plana simples, fechada, contínua por partes e **orientada positivamente**, e seja \\(D\\) a região delimitada por \\(C\\). Se \\(P\\) e \\(Q\\) têm derivadas parciais de primeira ordem contínuas numa região aberta que contém \\(D\\), então

\\\[\\oint_C P\\,dx+Q\\,dy=\\iint_D\\Big(\\frac{\\partial Q}{\\partial x}-\\frac{\\partial P}{\\partial y}\\Big)\\,dA .\\\]

**Orientação positiva** é o sentido anti-horário, com a região sempre à esquerda de quem percorre a curva. Se o enunciado pedir sentido **horário**, calcule normalmente e troque o sinal.

Relembrando integrais duplas

| Retângulo | \\(\\displaystyle\\int_c^d\\!\\!\\int_a^b f\\,dx\\,dy\\) |
| --- | --- |
| Entre funções de \\(x\\) | \\(a\\le x\\le b,\\ f_1(x)\\le y\\le f_2(x)\\ \\Rightarrow\\ \\displaystyle\\int_a^b\\!\\!\\int\_{f_1}^{f_2}f\\,dy\\,dx\\) |
| Entre funções de \\(y\\) | \\(c\\le y\\le d,\\ g_1(y)\\le x\\le g_2(y)\\ \\Rightarrow\\ \\displaystyle\\int_c^d\\!\\!\\int\_{g_1}^{g_2}f\\,dx\\,dy\\) |
| Coordenadas polares | \\(x=r\\cos\\theta,\\ y=r\\sen\\theta,\\ x^2+y^2=r^2,\\ dA=r\\,dr\\,d\\theta\\) (o jacobiano é \\(r\\)) |

**Atalho:** se \\(Q_x-P_y=k\\) for constante, a resposta é \\(k\\cdot\\text{Área}(D)\\).

**Círculo deslocado**, \\(x^2+(y-b)^2=a^2\\): use \\(x=r\\cos\\theta,\\ y=b+r\\sen\\theta\\). O jacobiano continua sendo \\(r\\).

**Elipse** \\(\\tfrac{x^2}{a^2}+\\tfrac{y^2}{b^2}=1\\): use \\(x=ar\\cos\\theta,\\ y=br\\sen\\theta\\), \\(0\\le r\\le1\\). O jacobiano é \\(ab\\,r\\) e a área é \\(\\pi ab\\).

Exemplo 4.1 · caderno 01/10

\\(\\displaystyle\\oint_C\\frac{x^2-y^2}{2}\\,dx+\\Big(\\frac{x^2}{2}+y^4\\Big)dy\\), com \\(D=\\{(x,y)\\mid 1\\le x^2+y^2\\le4,\\ x\\ge0,\\ y\\ge0\\}\\), orientada positivamente.

\\(P_y=-y\\), \\(Q_x=x\\Rightarrow Q_x-P_y=x+y\\). Em polares, \\(0\\le\\theta\\le\\tfrac\\pi2,\\ 1\\le r\\le2\\):

\\\[\\int_1^2\\!\\!\\int_0^{\\pi/2}r(\\cos\\theta+\\sen\\theta)\\,r\\,d\\theta\\,dr=\\int_1^2 r^2\\big\[\\sen\\theta-\\cos\\theta\\big\]\_0^{\\pi/2}dr=2\\Big\[\\tfrac{r^3}{3}\\Big\]\_1^2=\\frac{14}{3}.\\\]

Exemplo 4.2 · caderno 01/10

\\(\\displaystyle\\oint_C(e^x+y^2)\\,dx+(e^y+x^2)\\,dy\\), sendo \\(C\\) a fronteira da região entre \\(y=x^2\\) e \\(y=x\\), orientada positivamente.

\\(Q_x-P_y=2x-2y\\); \\(R:\\ 0\\le x\\le1,\\ x^2\\le y\\le x\\).

\\\[\\int_0^1\\!\\!\\int\_{x^2}^{x}(2x-2y)\\,dy\\,dx=\\int_0^1\\big(x^2-2x^3+x^4\\big)dx=\\tfrac13-\\tfrac12+\\tfrac15=\\frac{1}{30}.\\\]

### Exercícios da lista

**G1** \\(\\oint_C x^2\\,dx+(4x+y)\\,dy\\), sendo \\(C\\) o triângulo de vértices \\((0,0),(1,2),(2,0)\\), orientado positivamente.

[ ] feito

Ver resolução

\\(Q_x-P_y=4-0=4\\). Pelo atalho, a resposta é \\(4\\cdot\\text{Área}\\), com área \\(=\\tfrac12\\cdot2\\cdot2=2\\). Pela integral: \\(0\\le y\\le2,\\ \\tfrac y2\\le x\\le2-\\tfrac y2\\), \\(\\int_0^2 4(2-y)\\,dy=8\\).

\\(8\\)

**G2** \\(\\oint_C(\\ln x-2y)\\,dx+(2x+e^y)\\,dy\\), ao longo da elipse \\(x^2+\\dfrac{y^2}{9}=1\\).

[ ] feito

Ver resolução

\\(Q_x-P_y=2-(-2)=4\\). Com \\(x=r\\cos\\theta,\\ y=3r\\sen\\theta\\), o jacobiano é \\(3r\\), com \\(0\\le r\\le1\\), \\(0\\le\\theta\\le2\\pi\\):

\\\[\\int_0^{2\\pi}\\!\\!\\int_0^1 4\\cdot3r\\,dr\\,d\\theta=12\\cdot\\tfrac12\\cdot2\\pi=12\\pi .\\\]

Ou pelo atalho: \\(4\\cdot\\pi\\cdot1\\cdot3\\).

\\(12\\pi\\)

**G3** \\(\\oint_C\\big(y^2+\\sqrt{4-x^2}\\big)dx+(\\ln y-4x)\\,dy\\), ao longo do retângulo \\((0,0),(3,0),(3,2),(0,2)\\), anti-horário.

[ ] feito

Ver resolução

\\(P_y=2y,\\ Q_x=-4\\Rightarrow Q_x-P_y=-4-2y\\).

\\\[\\int_0^3\\!\\!\\int_0^2(-4-2y)\\,dy\\,dx=\\int_0^3(-8-4)\\,dx=-36 .\\\] \\(-36\\)

**G4** \\(\\oint_C(-2x^2y)\\,dx+Q(y)\\,dy\\), onde \\(Q\\) depende só de \\(y\\) (na lista, \\(\\sqrt{8-\\ln(y+2)}\\)), ao longo do paralelogramo \\(A(0,0),B(2,0),C(3,2),D(1,2)\\), **sentido horário**.

[ ] feito

Ver resolução

\\(Q_x=0,\\ P_y=-2x^2\\Rightarrow Q_x-P_y=2x^2\\). Os lados inclinados são \\(x=\\tfrac y2\\) e \\(x=2+\\tfrac y2\\).

\\\[\\int_0^2\\!\\!\\int\_{y/2}^{2+y/2}2x^2\\,dx\\,dy=\\tfrac23\\int_0^2\\Big(8+6y+\\tfrac32y^2\\Big)dy=\\tfrac23\\cdot32=\\tfrac{64}{3}.\\\]

Como o sentido é horário, troque o sinal.

\\(-\\dfrac{64}{3}\\)

**G5** \\(\\oint_C x\\,dx+xy\\,dy\\), ao longo do paralelogramo \\(A(1,1),B(3,2),C(4,4),D(2,3)\\), anti-horário. *(Ficou incompleto no caderno.)*

[ ] feito

Ver resolução

\\(Q_x-P_y=y-0=y\\), então \\(\\oint=\\iint_D y\\,dA\\).

**Caminho rápido (centroide):** \\(\\iint_D y\\,dA=\\bar y\\cdot\\text{Área}\\).

- Área: \\(\\overrightarrow{AB}=(2,1)\\), \\(\\overrightarrow{AD}=(1,2)\\) ⇒ \\(|2\\cdot2-1\\cdot1|=3\\).
- O centroide de um paralelogramo é o ponto médio das diagonais: \\(\\big(\\tfrac{1+4}{2},\\tfrac{1+4}{2}\\big)=(2{,}5;\\ 2{,}5)\\).

**Caminho da lista:** divida em três faixas verticais: \\(1\\le x\\le2\\) com \\(\\tfrac{x+1}{2}\\le y\\le2x-1\\); \\(2\\le x\\le3\\) com \\(\\tfrac{x+1}{2}\\le y\\le\\tfrac x2+2\\); \\(3\\le x\\le4\\) com \\(2x-4\\le y\\le\\tfrac x2+2\\). Somando as três integrais de \\(y\\), o resultado é o mesmo.

\\(3\\cdot2{,}5=\\dfrac{15}{2}\\)

**G6** \\(\\oint_C -3x^2y\\,dx+3xy^2\\,dy\\), sendo \\(C\\) a circunferência \\(x^2+(y+2)^2=4\\), anti-horário.

[ ] feito

Ver resolução

\\(Q_x-P_y=3y^2+3x^2\\). Círculo de centro \\((0,-2)\\) e raio 2: \\(x=r\\cos\\theta,\\ y=r\\sen\\theta-2\\), \\(0\\le r\\le2\\).

\\(x^2+y^2=r^2-4r\\sen\\theta+4\\).

\\\[\\int_0^{2\\pi}\\!\\!\\int_0^2 3\\big(r^2-4r\\sen\\theta+4\\big)r\\,dr\\,d\\theta=3\\cdot2\\pi\\int_0^2(r^3+4r)\\,dr=6\\pi(4+8)=72\\pi .\\\]

O termo com \\(\\sen\\theta\\) se anula ao integrar de \\(0\\) a \\(2\\pi\\). Confira o sentido no enunciado original.

\\(72\\pi\\)

**G7** \\(\\oint_C y\\,dx\\), sendo \\(C\\) o triângulo de vértices \\((0,1),(2,2),(3,1)\\), **sentido horário**.

[ ] feito

Ver resolução

\\(Q_x-P_y=0-1=-1\\). Retas: \\(x=2y-2\\) e \\(x=-y+4\\), \\(1\\le y\\le2\\).

\\\[\\int_1^2\\!\\!\\int\_{2y-2}^{-y+4}(-1)\\,dx\\,dy=-\\int_1^2(6-3y)\\,dy=-\\tfrac32\\ \\text{(anti-horário)}.\\\] Horário: \\(\\dfrac32\\)

**G9** \\(\\oint_C\\sqrt y\\,dx+\\sqrt x\\,dy\\), sendo \\(C\\) o contorno formado por \\(y=0\\), \\(x=1\\) e \\(y=x^2\\), anti-horário.

[ ] feito

Ver resolução

\\(Q_x-P_y=\\dfrac{1}{2\\sqrt x}-\\dfrac{1}{2\\sqrt y}\\), com \\(0\\le x\\le1,\\ 0\\le y\\le x^2\\).

\\\[\\int_0^1\\Big\[\\frac{y}{2\\sqrt x}-\\sqrt y\\Big\]\_0^{x^2}dx=\\int_0^1\\Big(\\tfrac12x^{3/2}-x\\Big)dx=\\tfrac15-\\tfrac12 .\\\] \\(-\\dfrac{3}{10}\\)

**G10** \\(\\oint_C e^x\\,dx+(e^y+1)\\,dy\\), sendo \\(C\\) o triângulo \\(A(-1,2),B(-3,1),C(1,0)\\).

[ ] feito

Ver resolução

\\(P\\) depende só de \\(x\\) e \\(Q\\) só de \\(y\\), então \\(Q_x-P_y=0-0=0\\). Você nem precisa montar a região.

\\(0\\)

**G11** \\(\\oint_C\\big(e^{x^2}+y^2\\big)dx+\\big(x+\\sqrt{1+y^3}\\big)dy\\), sendo \\(C\\) o quadrado \\(\[0,1\]\\times\[0,1\]\\), anti-horário.

[ ] feito

Ver resolução

\\(Q_x-P_y=1-2y\\): \\(\\displaystyle\\int_0^1\\!\\!\\int_0^1(1-2y)\\,dy\\,dx=\\int_0^1\\big\[y-y^2\\big\]\_0^1dx=0\\).

Aqui o Green é essencial: a integral de \\(e^{x^2}\\) direto seria impossível.

\\(0\\)

## 5Superfícies: representação e parametrização

Caderno · 07/10, 08/10 e 14/10 · PDF "Parametrização de superfície" · prova de 26/11

Representações

**Implícita:** uma superfície \\(S\\subset\\mathbb R^3\\) é o conjunto dos pontos que satisfazem \\(f(x,y,z)=0\\). Exemplos:

- Esfera: \\(x^2+y^2+z^2-1=0\\).
- Paraboloide: \\(z-x^2-y^2=0\\).
- Cilindro de raio 2 com \\(x\\) livre: \\(y^2+z^2-4=0\\).
- Plano: \\(y-2=0\\), com \\(x\\) e \\(z\\) livres.

**Variável livre:** a variável que não aparece na equação percorre de \\(-\\infty\\) a \\(\\infty\\). É o eixo do cilindro ou a direção do plano.

**Explícita:** quando é possível isolar uma variável, \\(z=f(x,y)\\), a superfície é gráfico de função. Exemplo: \\(z=x^2+y^2\\).

Parametrização de gráficos

Se \\(S\\) é o gráfico de uma função de duas variáveis, os parâmetros são as variáveis independentes e a outra componente é dada pela função:

\\\[z=f(x,y)\\ \\Rightarrow\\ \\vec r(x,y)=(x,\\ y,\\ f(x,y)),\\qquad y=g(x,z)\\ \\Rightarrow\\ \\vec r(x,z)=(x,\\ g(x,z),\\ z).\\\]

Exemplos: paraboloide \\(z=x^2+y^2\\) ⇒ \\(\\vec r(x,y)=(x,y,x^2+y^2)\\); paraboloide \\(y=x^2+z^2\\) ⇒ \\(\\vec r(x,z)=(x,x^2+z^2,z)\\); plano \\(y=2\\) ⇒ \\(\\vec r(x,z)=(x,2,z)\\).

**Não esqueça a região \\(R\\)** dos parâmetros. Ela é a projeção de \\(S\\) no plano dos parâmetros.

Superfícies que não são gráficos

**Esfera** \\(x^2+y^2+z^2=a^2\\) (centro na origem, raio \\(a\\)), onde \\(u\\) é a "longitude" e \\(v\\) a "latitude":

\\\[\\vec r(u,v)=(a\\cos v\\cos u,\\ a\\cos v\\sen u,\\ a\\sen v),\\qquad 0\\le u\\le2\\pi,\\ \\ -\\tfrac\\pi2\\le v\\le\\tfrac\\pi2 .\\\]

**Cilindro de raio \\(a\\)** (centro na origem): o eixo é a variável livre \\(v\\).

| Eixo \\(z\\): \\(x^2+y^2=a^2\\) | \\(\\vec r(u,v)=(a\\cos u,\\ a\\sen u,\\ v)\\) |
| --- | --- |
| Eixo \\(y\\): \\(x^2+z^2=a^2\\) | \\(\\vec r(u,v)=(a\\cos u,\\ v,\\ a\\sen u)\\) |
| Eixo \\(x\\): \\(y^2+z^2=a^2\\) | \\(\\vec r(u,v)=(v,\\ a\\cos u,\\ a\\sen u)\\) |

Em todos, \\(0\\le u\\le2\\pi\\) e \\(v\\) é limitado pelos planos do enunciado.

**Cone e paraboloide em polares** (útil quando a região é circular): \\(z=\\sqrt{x^2+y^2}\\Rightarrow\\vec r(r,\\theta)=(r\\cos\\theta,r\\sen\\theta,r)\\); \\(z=x^2+y^2\\Rightarrow\\vec r(r,\\theta)=(r\\cos\\theta,r\\sen\\theta,r^2)\\).

### Exercícios

**5.1** Esboce e parametrize \\(z=x^2+y^2+2\\) entre os planos \\(z=3\\) e \\(z=6\\), identificando a variação dos parâmetros.

[ ] feito

Ver resolução

\\(\\vec r(x,y)=(x,y,x^2+y^2+2)\\). Com \\(z=3\\Rightarrow x^2+y^2=1\\) e \\(z=6\\Rightarrow x^2+y^2=4\\).

\\(R=\\{(x,y)\\mid 1\\le x^2+y^2\\le4\\}\\)

**5.2** Parametrize o plano \\(x+y+z-1=0\\) no 1º octante.

[ ] feito

Ver resolução

\\(z=1-x-y\\), então \\(\\vec r(x,y)=(x,y,1-x-y)\\). A projeção no plano \\(xy\\) é o triângulo limitado por \\(x=0\\), \\(y=0\\) e \\(x+y=1\\).

\\(R:\\ 0\\le x\\le1,\\ 0\\le y\\le1-x\\)

**5.3** Esfera \\(x^2+y^2+z^2=16\\). (a) Ache os parâmetros dos pontos \\((4,0,0)\\), \\((0,0,-4)\\), \\((0,-4,0)\\). (b) Ache os pontos correspondentes aos parâmetros \\((0,\\tfrac\\pi2)\\), \\((\\tfrac\\pi4,\\tfrac\\pi4)\\), \\((\\pi,\\tfrac\\pi2)\\).

[ ] feito

Ver resolução

\\(\\vec r(u,v)=(4\\cos v\\cos u,\\ 4\\cos v\\sen u,\\ 4\\sen v)\\). Comece sempre por \\(z\\) para achar \\(v\\).

(a) \\((4,0,0)\\): \\(\\sen v=0\\Rightarrow v=0\\); \\(\\cos u=1\\Rightarrow u=0\\). Logo, \\((0,0)\\).

\\((0,0,-4)\\): \\(\\sen v=-1\\Rightarrow v=-\\tfrac\\pi2\\) (polo sul; \\(u\\) qualquer). Logo, \\((u,-\\tfrac\\pi2)\\).

\\((0,-4,0)\\): \\(v=0\\); \\(\\sen u=-1\\Rightarrow u=\\tfrac{3\\pi}2\\). Logo, \\((\\tfrac{3\\pi}{2},0)\\).

(b) \\(\\vec r(0,\\tfrac\\pi2)=(0,0,4)\\); \\(\\vec r(\\tfrac\\pi4,\\tfrac\\pi4)=(2,2,2\\sqrt2)\\); \\(\\vec r(\\pi,\\tfrac\\pi2)=(0,0,4)\\).

Atenção: \\(v=-\\pi/2\\), não \\(3\\pi/2\\)

**5.4** A partir do cilindro em torno de \\(z\\), parametrize os cilindros de raio \\(a\\) em torno do eixo \\(y\\) e do eixo \\(x\\).

[ ] feito

Ver resolução

Eixo \\(y\\): \\(\\vec r(u,v)=(a\\cos u,\\ v,\\ a\\sen u)\\). Eixo \\(x\\): \\(\\vec r(u,v)=(v,\\ a\\cos u,\\ a\\sen u)\\). Em ambos, \\(0\\le u\\le2\\pi\\) e \\(-\\infty\\lt v\\lt\\infty\\).

A variável do eixo vira \\(v\\)

## 6Vetor normal a uma superfície

Caderno · 14/10 · prova de 26/11

Definição

Se \\(S\\) é parametrizada por \\(\\vec r(u,v)\\), um vetor normal a \\(S\\) é o produto vetorial das derivadas parciais:

\\\[\\vec n=\\frac{\\partial\\vec r}{\\partial u}\\times\\frac{\\partial\\vec r}{\\partial v},\\qquad |\\vec n|=\\sqrt{n_1^2+n_2^2+n_3^2}.\\\]

O vetor \\(-\\vec n\\) também é normal. Por isso é preciso descobrir para onde \\(\\vec n\\) aponta.

Atalhos para gráficos

| \\(z=f(x,y)\\) | \\(\\vec n=(-f_x,\\ -f_y,\\ 1)\\) | \\(\|\\vec n\|=\\sqrt{1+f_x^2+f_y^2}\\) |
| --- | --- | --- |
| \\(y=g(x,z)\\) | \\(\\vec r_x\\times\\vec r_z=(g_x,\\ -1,\\ g_z)\\) | \\(\|\\vec n\|=\\sqrt{1+g_x^2+g_z^2}\\) |
| \\(x=h(y,z)\\) | \\(\\vec r_y\\times\\vec r_z=(1,\\ -h_y,\\ -h_z)\\) | \\(\|\\vec n\|=\\sqrt{1+h_y^2+h_z^2}\\) |

**Para guardar:** esfera de raio \\(a\\) ⇒ \\(\\vec n=a\\cos v\\,(x,y,z)\\), que aponta para fora, com \\(|\\vec n|=a^2\\cos v\\). Cilindro \\(x^2+y^2=a^2\\) ⇒ \\(\\vec n=(a\\cos u,a\\sen u,0)\\), para fora, com \\(|\\vec n|=a\\).

Para onde aponta \\(\\vec n\\)?

1. Escolha um ponto \\(P\\) simples sobre \\(S\\).
2. Ache os parâmetros \\((u,v)\\) de \\(P\\).
3. Substitua em \\(\\vec n\\) e desenhe a seta a partir de \\(P\\).

Exemplo 6.1 · caderno 14/10

Cilindro \\(x^2+y^2=4\\), \\(-3\\le z\\le3\\): \\(\\vec r(u,v)=(2\\cos u,2\\sen u,v)\\).

\\(\\vec r_u=(-2\\sen u,2\\cos u,0)\\), \\(\\vec r_v=(0,0,1)\\).

\\\[\\vec n=\\begin{vmatrix}\\vec i&\\vec j&\\vec k\\\\-2\\sen u&2\\cos u&0\\\\0&0&1\\end{vmatrix}=(2\\cos u,\\ 2\\sen u,\\ 0).\\\]

Em \\(P(0,2,0)\\): \\(u=\\tfrac\\pi2,\\ v=0\\Rightarrow\\vec n=(0,2,0)=2\\vec j\\). Aponta para **fora** do cilindro. Em \\(Q(0,-2,3)\\), \\(\\vec n=-2\\vec j\\), também para fora.

### Exercício

**6.1** \\(S\\): \\(z=x^2\\) cortada pelos planos \\(y=1\\) e \\(y=4\\); ponto \\(P(2,3,4)\\). (a) Esboce. (b) Parametrize. (c) Ache \\(\\vec n\\). (d) Calcule \\(\\vec n\\) em \\(P\\). (e) Diga para onde aponta. (f) Calcule \\(|\\vec n|\\) em \\(P\\).

[ ] feito

Ver resolução

(b) \\(\\vec r(x,y)=(x,y,x^2)\\), \\(x\\in\\mathbb R\\), \\(1\\le y\\le4\\).

(c) \\(\\vec r_x=(1,0,2x)\\), \\(\\vec r_y=(0,1,0)\\Rightarrow\\vec n=(-2x,0,1)\\).

(d) Em \\(P\\): \\(\\vec n=(-4,0,1)\\).

(e) Aponta para dentro da concavidade (o lado de cima da "calha").

\\(|\\vec n|=\\sqrt{17}\\)

## 7Integral de superfície de campo escalar e área

Caderno · 15/10, 21/10 e 22/10 · Lista "integrais de superfície: campo escalar" · prova de 26/11

Definição

Seja \\(S\\) uma superfície suave representada por \\(\\vec r(u,v)\\), \\((u,v)\\in R\\), e \\(f\\) um campo escalar definido e limitado sobre \\(S\\). A integral de superfície de \\(f\\) sobre \\(S\\) é

\\\[\\iint_S f\\,dS=\\iint_R f\\big(\\vec r(u,v)\\big)\\,\\Big|\\frac{\\partial\\vec r}{\\partial u}\\times\\frac{\\partial\\vec r}{\\partial v}\\Big|\\,dA,\\\]

quando a integral dupla à direita existe. Se \\(S\\) é suave por partes (como um cubo), a integral é a **soma** das integrais sobre cada parte.

**Para gráficos** \\(z=z(x,y)\\): \\(dS=\\sqrt{1+z_x^2+z_y^2}\\,dA\\).

Área de superfície e comparação \\\[\\text{Área}(S)=\\iint_S 1\\,dS=\\iint_R|\\vec n|\\,dA .\\\]

| \\(\\iint_R 1\\,dA\\) | área da região plana \\(R\\) |
| --- | --- |
| \\(\\iiint_T 1\\,dV\\) | volume do sólido \\(T\\) |
| \\(\\iint_S 1\\,dS=\\iint_R\|\\vec n\|\\,dA\\) | área da superfície \\(S\\) |

Roteiro

1. Parametrize \\(S\\) e defina \\(R\\).
2. Substitua: \\(f(\\vec r(u,v))\\).
3. Calcule \\(\\vec n=\\vec r_u\\times\\vec r_v\\) e \\(|\\vec n|\\).
4. Integre \\(f\\cdot|\\vec n|\\) em \\(R\\). Use polares se \\(R\\) for circular.

Exemplo 7.1 · caderno 15/10

\\(\\displaystyle\\iint_S(z-x^2+xy^2-1)\\,dS\\), com \\(\\vec r(u,v)=u\\vec i+v\\vec j+(u^2+1)\\vec k\\), \\(0\\le u\\le2\\), \\(0\\le v\\le5\\).

\\(f(\\vec r)=(u^2+1)-u^2+uv^2-1=uv^2\\). \\(\\vec r_u=(1,0,2u)\\), \\(\\vec r_v=(0,1,0)\\Rightarrow\\vec n=(-2u,0,1)\\), \\(|\\vec n|=\\sqrt{4u^2+1}\\).

\\\[\\int_0^2\\!\\!\\int_0^5uv^2\\sqrt{4u^2+1}\\,dv\\,du=\\frac{125}{3}\\int_0^2u\\sqrt{4u^2+1}\\,du=\\frac{125}{3}\\cdot\\frac{1}{12}\\Big\[(4u^2+1)^{3/2}\\Big\]\_0^2=\\frac{125}{36}\\big(17\\sqrt{17}-1\\big).\\\]

Substituição: \\(t=4u^2+1\\), \\(dt=8u\\,du\\).

Exemplo 7.2 · caderno 21/10 · área

Área do paraboloide \\(z=2(x^2+y^2)\\) abaixo do plano \\(z=8\\).

A interseção é \\(x^2+y^2=4\\Rightarrow R:\\ 0\\le r\\le2,\\ 0\\le\\theta\\le2\\pi\\). \\(|\\vec n|=\\sqrt{1+16x^2+16y^2}=\\sqrt{1+16r^2}\\).

\\\[A=\\int_0^{2\\pi}\\!\\!\\int_0^2\\sqrt{1+16r^2}\\,r\\,dr\\,d\\theta=2\\pi\\cdot\\frac{1}{48}\\Big\[(1+16r^2)^{3/2}\\Big\]\_0^2=\\frac{\\pi\\,(65\\sqrt{65}-1)}{24}\\ \\text{u.a.}\\\]

### Exercícios: campo escalar

**7.1** \\(\\iint_S(x+y+z)\\,dS\\), sendo \\(S\\) (a) a face superior e (b) a face frontal (\\(x=1\\)) do cubo \\(0\\le x,y,z\\le1\\).

[ ] feito

Ver resolução

(a) \\(\\vec r(x,y)=(x,y,1)\\), \\(|\\vec n|=1\\): \\(\\int_0^1\\!\\int_0^1(x+y+1)\\,dx\\,dy=\\tfrac12+\\tfrac12+1=2\\).

(b) \\(\\vec r(y,z)=(1,y,z)\\), \\(|\\vec n|=1\\): \\(\\int_0^1\\!\\int_0^1(1+y+z)\\,dy\\,dz=2\\).

(a) 2 · (b) 2

**7.2** \\(\\iint_S x^2z\\,dS\\), sendo \\(S\\) a porção do cone \\(z=\\sqrt{x^2+y^2}\\) entre os planos \\(z=1\\) e \\(z=4\\).

[ ] feito

Ver resolução

\\(z_x=\\tfrac{x}{\\sqrt{x^2+y^2}}\\), \\(z_y=\\tfrac{y}{\\sqrt{x^2+y^2}}\\Rightarrow|\\vec n|=\\sqrt{1+\\tfrac{x^2+y^2}{x^2+y^2}}=\\sqrt2\\). Em polares, \\(1\\le r\\le4\\), com \\(f=r^2\\cos^2\\theta\\cdot r\\).

\\\[\\int_0^{2\\pi}\\!\\!\\int_1^4 r^3\\cos^2\\theta\\,\\sqrt2\\,r\\,dr\\,d\\theta=\\sqrt2\\cdot\\pi\\cdot\\Big\[\\tfrac{r^5}{5}\\Big\]\_1^4=\\frac{1023\\sqrt2\\,\\pi}{5}.\\\] \\(\\dfrac{1023\\sqrt2\\,\\pi}{5}\\)

**7.3** \\(\\iint_S(x+z)\\,dS\\), sendo \\(S\\) o plano \\(2x+2y+z=6\\) no 1º octante.

[ ] feito

Ver resolução

\\(z=6-2x-2y\\), \\(|\\vec n|=\\sqrt{1+4+4}=3\\), \\(R:\\ 0\\le x\\le3,\\ 0\\le y\\le3-x\\).

\\\[\\int_0^3\\!\\!\\int_0^{3-x}(6-x-2y)\\cdot3\\,dy\\,dx=\\int_0^3(27-9x)\\,dx=81-\\tfrac{81}{2}.\\\] \\(\\dfrac{81}{2}\\)

**7.4** \\(\\iint_S xyz\\,dS\\), sendo \\(S\\) o plano \\(3x+2y+z=12\\) delimitado por \\(y=0,\\ y=2,\\ x=1,\\ x=0\\).

[ ] feito

Ver resolução

\\(z=12-2y-3x\\), \\(|\\vec n|=\\sqrt{1+9+4}=\\sqrt{14}\\), \\(0\\le x\\le1,\\ 0\\le y\\le2\\).

\\\[\\sqrt{14}\\int_0^2\\!\\!\\int_0^1xy(12-2y-3x)\\,dx\\,dy=\\sqrt{14}\\int_0^2 y(5-y)\\,dy=\\sqrt{14}\\Big(10-\\tfrac83\\Big).\\\] \\(\\dfrac{22\\sqrt{14}}{3}\\)

**7.5** \\(\\iint_S xz\\,dS\\), sendo \\(S\\) a parte de \\(y=x^2\\) delimitada por \\(z=0,\\ z=4,\\ x=0,\\ x=2\\).

[ ] feito

Ver resolução

\\(\\vec r(x,z)=(x,x^2,z)\\), \\(|\\vec n|=\\sqrt{4x^2+1}\\).

\\\[\\int_0^4 z\\,dz\\cdot\\int_0^2x\\sqrt{4x^2+1}\\,dx=8\\cdot\\frac{17\\sqrt{17}-1}{12}.\\\] \\(\\dfrac{2(17\\sqrt{17}-1)}{3}\\)

**7.6** \\(\\iint_S x(y^2+z^2)\\,dS\\), sendo \\(S\\) o hemisfério da frente (\\(x\\ge0\\)) da esfera \\(x^2+y^2+z^2=9\\).

[ ] feito

Ver resolução

\\(x=\\sqrt{9-y^2-z^2}\\); \\(|\\vec n|=\\sqrt{1+x_y^2+x_z^2}=\\dfrac{3}{\\sqrt{9-y^2-z^2}}\\). O fator \\(x\\) cancela com o denominador:

\\\[\\iint 3(y^2+z^2)\\,dy\\,dz=3\\int_0^{2\\pi}\\!\\!\\int_0^3r^3\\,dr\\,d\\theta=3\\cdot\\tfrac{81}{4}\\cdot2\\pi .\\\] \\(\\dfrac{243\\pi}{2}\\)

**7.7** \\(\\iint_S x^2z\\,dS\\), sendo \\(S\\) o cilindro \\(x^2+y^2=1\\), \\(0\\le z\\le1\\).

[ ] feito

Ver resolução

\\(\\vec r=(\\cos u,\\sen u,v)\\), \\(|\\vec n|=1\\): \\(\\displaystyle\\int_0^1\\!\\!\\int_0^{2\\pi}\\cos^2u\\cdot v\\,du\\,dv=\\pi\\cdot\\tfrac12\\).

\\(\\dfrac{\\pi}{2}\\)

**7.8** \\(\\iint_S(x^2+y^2)\\,dS\\), sendo \\(S\\) a esfera \\(x^2+y^2+z^2=16\\).

[ ] feito

Ver resolução

\\(x^2+y^2=16\\cos^2v\\), \\(|\\vec n|=16\\cos v\\).

\\\[\\int_0^{2\\pi}\\!\\!\\int\_{-\\pi/2}^{\\pi/2}256\\cos^3v\\,dv\\,du=256\\cdot\\tfrac43\\cdot2\\pi .\\\]

\\(\\int\\cos^3v\\,dv=\\int(1-\\sen^2v)\\cos v\\,dv\\), com \\(t=\\sen v\\).

\\(\\dfrac{2048\\pi}{3}\\)

### Exercícios: área de superfície

**A1** Área da parte do plano \\(2x+2y+3z=6\\) no 1º octante.

[ ] feito

Ver resolução

\\(z=2-\\tfrac23x-\\tfrac23y\\Rightarrow|\\vec n|=\\sqrt{1+\\tfrac49+\\tfrac49}=\\tfrac{\\sqrt{17}}3\\). A região é o triângulo de catetos 3, com área \\(\\tfrac92\\).

\\(\\dfrac{9}{2}\\cdot\\dfrac{\\sqrt{17}}{3}=\\dfrac{3\\sqrt{17}}{2}\\) u.a.

**A2** Área da superfície \\(y=3-(x^2+z^2)\\) interceptada pelo plano \\(y=0\\).

[ ] feito

Ver resolução

\\(y=0\\Rightarrow x^2+z^2=3\\Rightarrow 0\\le r\\le\\sqrt3\\). \\(|\\vec n|=\\sqrt{1+4r^2}\\).

\\\[\\int_0^{2\\pi}\\!\\!\\int_0^{\\sqrt3}\\sqrt{1+4r^2}\\,r\\,dr\\,d\\theta=2\\pi\\cdot\\tfrac1{12}\\Big\[(1+4r^2)^{3/2}\\Big\]\_0^{\\sqrt3}.\\\] \\(\\dfrac{\\pi}{6}\\big(13\\sqrt{13}-1\\big)\\) u.a.

**A3** Área da parte do paraboloide \\(x=y^2+z^2\\) delimitada por \\(x=4\\) e \\(x=9\\).

[ ] feito

Ver resolução

\\(2\\le r\\le3\\), \\(|\\vec n|=\\sqrt{1+4r^2}\\).

\\\[2\\pi\\cdot\\tfrac{1}{12}\\Big\[(1+4r^2)^{3/2}\\Big\]\_2^3=\\tfrac\\pi6\\big(37^{3/2}-17^{3/2}\\big).\\\] \\(\\dfrac{\\pi}{6}\\big(37\\sqrt{37}-17\\sqrt{17}\\big)\\) u.a.

**A4** Área da superfície fechada formada por \\(x^2+y^2=9\\), \\(z=-2\\) e \\(z=4\\).

[ ] feito

Ver resolução

Lateral: \\(\\vec r=(3\\cos u,3\\sen u,v)\\), \\(|\\vec n|=3\\): \\(\\int\_{-2}^4\\!\\int_0^{2\\pi}3\\,du\\,dv=36\\pi\\). Tampas: \\(9\\pi+9\\pi\\).

\\(54\\pi\\) u.a.

## 8Integral de superfície de campo vetorial (fluxo)

Caderno · 22/10 e 04/11 · Lista "integral de superfície: campo vetorial" · prova de 26/11

Definição

Seja \\(S\\) suave, dada por \\(\\vec r(u,v)\\), \\(\\hat n\\) um vetor normal unitário a \\(S\\) e \\(\\vec F\\) um campo vetorial definido sobre \\(S\\):

\\\[\\iint_S\\vec F\\cdot\\hat n\\,dS=\\iint_R\\vec F\\big(\\vec r(u,v)\\big)\\cdot\\hat n(u,v)\\,\\Big|\\frac{\\partial\\vec r}{\\partial u}\\times\\frac{\\partial\\vec r}{\\partial v}\\Big|\\,dA .\\\]

Como \\(\\hat n=\\pm\\dfrac{\\vec r_u\\times\\vec r_v}{|\\vec r_u\\times\\vec r_v|}\\), o módulo cancela:

\\\[\\boxed{\\ \\iint_S\\vec F\\cdot\\hat n\\,dS=\\pm\\iint_R\\vec F\\big(\\vec r(u,v)\\big)\\cdot\\big(\\vec r_u\\times\\vec r_v\\big)\\,dA\\ }\\\]

Se \\(S\\) é suave por partes, some as integrais sobre cada parte.

Regra do sinal

**(+)** se o lado de \\(S\\) pedido no enunciado é o lado para onde \\(\\vec n=\\vec r_u\\times\\vec r_v\\) aponta.

**(−)** se o lado pedido é o contrário.

Para decidir, teste \\(\\vec n\\) em um ponto (Seção 6).

Notação alternativa

\\(\\displaystyle\\iint_S F_1\\,dy\\,dz+F_2\\,dx\\,dz+F_3\\,dx\\,dy\\) significa \\(\\iint_S\\vec F\\cdot\\hat n\\,dS\\) com \\(\\vec F=(F_1,F_2,F_3)\\).

Exemplo 8.1 · caderno 22/10

\\(\\iint_S\\vec F\\cdot\\hat n\\,dS\\), com \\(\\vec F=(x,y,z)\\) e \\(S\\) o cilindro \\(x^2+z^2=16\\) limitado por \\(y=-2\\) e \\(y=2\\), **lado exterior**.

\\(\\vec r(u,v)=(4\\cos u,\\ v,\\ 4\\sen u)\\), \\(0\\le u\\le2\\pi\\), \\(-2\\le v\\le2\\).

\\(\\vec r_u=(-4\\sen u,0,4\\cos u)\\), \\(\\vec r_v=(0,1,0)\\Rightarrow\\vec n=(-4\\cos u,\\ 0,\\ -4\\sen u)\\).

Teste em \\(P(0,0,4)\\): \\(u=\\tfrac\\pi2,\\ v=0\\Rightarrow\\vec n=(0,0,-4)\\), que aponta para dentro. O lado pedido é o exterior, então o sinal é \\(-\\).

\\\[-\\int\_{-2}^{2}\\!\\!\\int_0^{2\\pi}(4\\cos u,v,4\\sen u)\\cdot(-4\\cos u,0,-4\\sen u)\\,du\\,dv=-\\int\_{-2}^2\\!\\!\\int_0^{2\\pi}(-16)\\,du\\,dv=128\\pi .\\\]

Exemplo 8.2 · caderno 22/10 e 04/11

\\(\\iint_S x\\,dy\\,dz+y\\,dx\\,dz+z\\,dx\\,dy\\), sendo \\(S\\) a **superfície interior** da esfera \\(x^2+y^2+z^2=81\\).

\\(\\vec r=(9\\cos v\\cos u,\\ 9\\cos v\\sen u,\\ 9\\sen v)\\Rightarrow\\vec n=81\\cos v\\,(\\cos v\\cos u,\\ \\cos v\\sen u,\\ \\sen v)\\).

\\(\\vec F\\cdot\\vec n=729\\cos v(\\cos^2v+\\sen^2v)=729\\cos v\\). Em \\(P(9,0,0)\\), \\(\\vec n=(81,0,0)\\), para fora. O lado pedido é o interior, então o sinal é \\(-\\).

\\\[-\\int\_{-\\pi/2}^{\\pi/2}\\!\\!\\int_0^{2\\pi}729\\cos v\\,du\\,dv=-1458\\pi\\big\[\\sen v\\big\]\_{-\\pi/2}^{\\pi/2}=-2916\\pi .\\\]

### Exercícios

**8.1** \\(\\iint_S\\vec F\\cdot\\hat n\\,dS\\), com \\(\\vec F=y\\vec i-x\\vec j\\) e \\(S\\) a parte da esfera \\(x^2+y^2+z^2=4\\) no 1º octante, normal para fora.

[ ] feito

Ver resolução

\\(0\\le u,v\\le\\tfrac\\pi2\\); \\(\\vec n=(4\\cos^2v\\cos u,\\ 4\\cos^2v\\sen u,\\ 4\\cos v\\sen v)\\), para fora (sinal +).

\\(\\vec F(\\vec r)=(2\\cos v\\sen u,\\ -2\\cos v\\cos u,\\ 0)\\Rightarrow\\vec F\\cdot\\vec n=8\\cos^3v\\sen u\\cos u-8\\cos^3v\\cos u\\sen u=0\\).

Faz sentido: o campo gira em torno do eixo \\(z\\) e é tangente à esfera.

\\(0\\)

**8.2** \\(\\vec F=x\\vec i+y\\vec j+z\\vec k\\), sendo \\(S\\) a parte do plano \\(2x+3y+4z=12\\) cortada por \\(x=0,\\ y=0,\\ x=1,\\ y=2\\), com normal de componente \\(z\\) não negativa.

[ ] feito

Ver resolução

\\(z=3-\\tfrac12x-\\tfrac34y\\). \\(\\vec r_x=(1,0,-\\tfrac12)\\), \\(\\vec r_y=(0,1,-\\tfrac34)\\Rightarrow\\vec n=(\\tfrac12,\\tfrac34,1)\\), com \\(n_z\\gt0\\) (sinal +).

\\(\\vec F\\cdot\\vec n=\\tfrac x2+\\tfrac{3y}4+3-\\tfrac x2-\\tfrac{3y}{4}=3\\Rightarrow\\int_0^2\\!\\int_0^1 3\\,dx\\,dy=6\\).

\\(6\\)

**8.3** \\(\\iint_S dy\\,dz+dx\\,dz+dx\\,dy\\), sendo \\(S\\) a superfície exterior do cone \\(z=\\sqrt{x^2+y^2}\\) delimitada por \\(z=1\\) e \\(z=4\\).

[ ] feito

Ver resolução

\\(\\vec F=(1,1,1)\\). Em polares, \\(\\vec r=(r\\cos\\theta,r\\sen\\theta,r)\\), \\(1\\le r\\le4\\).

\\(\\vec r_r=(\\cos\\theta,\\sen\\theta,1)\\), \\(\\vec r\_\\theta=(-r\\sen\\theta,r\\cos\\theta,0)\\Rightarrow\\vec n=(-r\\cos\\theta,-r\\sen\\theta,r)\\).

\\(\\iint\\vec F\\cdot\\vec n=\\int_0^{2\\pi}\\!\\int_1^4r(1-\\cos\\theta-\\sen\\theta)\\,dr\\,d\\theta=\\tfrac{15}2\\cdot2\\pi=15\\pi\\).

Teste em \\((1,0,1)\\): \\(\\vec n=(-1,0,1)\\) aponta para o eixo, ou seja, para o lado interior. O enunciado pede o exterior, então troque o sinal.

\\(-15\\pi\\)

**8.4** \\(\\iint_S x^2\\,dy\\,dz+y^2\\,dx\\,dz+z^2\\,dx\\,dy\\), sendo \\(S\\) o plano \\(x+y=2\\) delimitado pelos planos coordenados e por \\(z=4\\), normal afastando-se da origem.

[ ] feito

Ver resolução

\\(\\vec r(x,z)=(x,2-x,z)\\), \\(0\\le x\\le2,\\ 0\\le z\\le4\\). \\(\\vec r_x\\times\\vec r_z=(-1,-1,0)\\), que aponta para a origem.

\\(\\vec F\\cdot\\vec n=-x^2-(2-x)^2\\Rightarrow\\int_0^4\\!\\int_0^2\\big(-x^2-(2-x)^2\\big)dx\\,dz=-4\\cdot\\tfrac{16}{3}=-\\tfrac{64}{3}\\).

O enunciado pede a normal afastando-se da origem, então o sinal é \\(-\\).

\\(\\dfrac{64}{3}\\)

**8.5** \\(\\iint_S x\\,dy\\,dz+y\\,dx\\,dz+z\\,dx\\,dy\\), sendo \\(S\\) dada por \\(x=u+v,\\ y=u-v,\\ z=1-2u\\), no 1º octante, normal afastando-se da origem.

[ ] feito

Ver resolução

\\(\\vec r_u=(1,1,-2)\\), \\(\\vec r_v=(1,-1,0)\\Rightarrow\\vec n=(-2,-2,-2)\\), que aponta para a origem. Então troque para \\((2,2,2)\\).

\\(\\vec F\\cdot(2,2,2)=2(u+v+u-v+1-2u)=2\\).

Limites: \\(z\\ge0\\Rightarrow u\\le\\tfrac12\\); \\(x\\ge0\\Rightarrow v\\ge-u\\); \\(y\\ge0\\Rightarrow v\\le u\\).

\\\[\\int_0^{1/2}\\!\\!\\int\_{-u}^{u}2\\,dv\\,du=\\int_0^{1/2}4u\\,du=\\tfrac12 .\\\] \\(\\dfrac12\\)

## 9Teorema da Divergência (Gauss)

Caderno · 05/11 · PDF "Teorema da divergência e Stokes" · prova de 26/11

Teorema

Se \\(S\\) é uma superfície **fechada**, fronteira do sólido \\(T\\), com normal apontando para fora, então

\\\[\\iint_S\\vec F\\cdot\\hat n\\,dS=\\iiint_T\\dvg\\vec F\\,dV,\\qquad \\dvg\\vec F=\\nabla\\cdot\\vec F=\\frac{\\partial F_1}{\\partial x}+\\frac{\\partial F_2}{\\partial y}+\\frac{\\partial F_3}{\\partial z}.\\\]

**Somente para superfícies fechadas!** Se o enunciado pedir o lado interior, troque o sinal.

Em vez de calcular 6 integrais (as faces de um cubo), você calcula uma integral tripla.

Exemplo 9.1 · caderno 05/11

\\(\\vec F=(x^2y,\\ y^2,\\ xz)\\), sendo \\(S\\) o cubo no 1º octante limitado pelos planos coordenados e por \\(x=1,\\ y=1,\\ z=1\\). Determine o fluxo de \\(\\vec F\\) através de \\(S\\).

\\(\\dvg\\vec F=2xy+2y+x\\).

\\\[\\int_0^1\\!\\!\\int_0^1\\!\\!\\int_0^1(2xy+2y+x)\\,dz\\,dy\\,dx=\\int_0^1\\big\[xy^2+y^2+xy\\big\]\_0^1dx=\\int_0^1(2x+1)\\,dx=2 .\\\]

### Exercícios

**9.1** Confira o Exemplo 8.2 por Gauss: fluxo de \\(\\vec F=(x,y,z)\\) através da esfera \\(x^2+y^2+z^2=81\\).

[ ] feito

Ver resolução

\\(\\dvg\\vec F=3\\). Volume da bola: \\(\\tfrac43\\pi\\cdot9^3=972\\pi\\). O fluxo para fora é \\(3\\cdot972\\pi=2916\\pi\\).

Lado interior: \\(-2916\\pi\\), igual ao 8.2

**9.2** (Extra) Fluxo para fora de \\(\\vec F=(x,y,z)\\) através do cilindro fechado \\(x^2+y^2=9\\), \\(-2\\le z\\le4\\) (a superfície do A4).

[ ] feito

Ver resolução

\\(\\dvg\\vec F=3\\); volume \\(=\\pi\\cdot9\\cdot6=54\\pi\\).

\\(162\\pi\\)

## 10Teorema de Stokes

Caderno · 05/11 · PDF "Teorema da divergência e Stokes" · prova de 26/11

Teorema

Se \\(C\\) é a curva fechada que forma a borda da superfície \\(S\\), então

\\\[\\oint_C\\vec F\\cdot d\\vec r=\\iint_S\\rot\\vec F\\cdot\\hat n\\,dS=\\pm\\iint_R\\rot\\vec F\\big(\\vec r(u,v)\\big)\\cdot\\big(\\vec r_u\\times\\vec r_v\\big)\\,dA .\\\]

A integral de linha é trocada por uma integral de superfície do rotacional. Isso é útil quando \\(C\\) tem vários trechos, como o triângulo de um plano cortado pelos eixos.

Green é o caso particular de Stokes no plano \\(xy\\): \\(\\rot\\vec F\\cdot\\vec k=Q_x-P_y\\).

Sinal: regra da mão direita

Curve os dedos da mão direita no sentido de \\(C\\). O polegar indica o lado de \\(\\vec n\\) que combina com essa orientação.

- Se o \\(\\vec n\\) que você calculou aponta para esse lado, o sinal é **(+)**. Exemplo: \\(C\\) anti-horário vista de cima e \\(\\vec n\\) com \\(z\\gt0\\).
- Caso contrário, o sinal é **(−)**.

Exemplo 10.1 · caderno 05/11

\\(\\oint_C y^2\\,dx+z^2\\,dy+x^2\\,dz\\), sendo \\(C\\) o contorno da parte do plano \\(x+y+z=3\\) no 1º octante, anti-horário.

\\(\\vec F=(y^2,z^2,x^2)\\Rightarrow\\rot\\vec F=(0-2z,\\ 0-2x,\\ 0-2y)=(-2z,-2x,-2y)\\).

\\(\\vec r(x,y)=(x,y,3-x-y)\\); \\(\\vec r_x=(1,0,-1)\\), \\(\\vec r_y=(0,1,-1)\\Rightarrow\\vec n=(1,1,1)\\), para cima. Como \\(C\\) é anti-horário, o sinal é +.

\\\[\\iint_R(-2z-2x-2y)\\,dA=-2\\iint_R\\underbrace{(x+y+z)}\_{=3}\\,dA=-6\\cdot\\text{Área}(R)=-6\\cdot\\tfrac92=-27 .\\\]

\\(R\\): \\(0\\le x\\le3,\\ 0\\le y\\le3-x\\).

### Exercícios da lista

**10.1** \\(\\oint_C y^2\\,dx+x^2\\,dz\\), sendo \\(C\\) o contorno do plano \\(2x+y+z=4\\) no 1º octante, anti-horário.

[ ] feito

Ver resolução

\\(\\vec F=(y^2,0,x^2)\\Rightarrow\\rot\\vec F=(0,-2x,-2y)\\).

\\(\\vec r(x,y)=(x,y,4-2x-y)\\); \\(\\vec r_x=(1,0,-2)\\), \\(\\vec r_y=(0,1,-1)\\Rightarrow\\vec n=(2,1,1)\\), para cima (sinal +).

\\(\\rot\\vec F\\cdot\\vec n=-2x-2y\\); \\(R:\\ 0\\le x\\le2,\\ 0\\le y\\le4-2x\\).

\\\[-2\\int_0^2\\!\\!\\int_0^{4-2x}(x+y)\\,dy\\,dx=-2\\int_0^2(8-4x)\\,dx=-2\\cdot8 .\\\] \\(-16\\)

**10.2** \\(\\oint_C y\\,dx+(x+y+2z)\\,dy+(x+2y)\\,dz\\), sendo \\(C\\) a interseção do cilindro \\(x^2+y^2=1\\) com o plano \\(z=y\\), anti-horário visto de cima.

[ ] feito

Ver resolução

\\(\\rot\\vec F=(2-2,\\ 0-1,\\ 1-1)=(0,-1,0)\\).

A superfície é a elipse do plano dentro do cilindro: \\(\\vec r(x,y)=(x,y,y)\\), \\(\\vec r_x=(1,0,0)\\), \\(\\vec r_y=(0,1,1)\\Rightarrow\\vec n=(0,-1,1)\\), para cima (sinal +).

\\(\\rot\\vec F\\cdot\\vec n=1\\Rightarrow\\iint_R1\\,dA\\) com \\(R\\) o disco \\(x^2+y^2\\le1\\).

No PDF foi usado \\(\\vec n=(0,1,-1)\\), que aponta para baixo, com sinal \\(-\\). Dá o mesmo resultado.

\\(\\pi\\)

## Formulário final

Para revisar na véspera e na manhã de cada prova.

| Assunto | Fórmula |
| --- | --- |
| Linha, escalar | \\(\\int_C f\\,ds=\\int_a^b f(\\vec r(t))\\,\|\\vec r\\,'(t)\|\\,dt\\) |
| Linha, vetorial | \\(\\int_C\\vec F\\cdot d\\vec r=\\int_a^b\\vec F(\\vec r(t))\\cdot\\vec r\\,'(t)\\,dt\\) |
| TFPIL | \\(\\rot\\vec F=\\vec0\\Rightarrow\\int_C\\vec F\\cdot d\\vec r=u(B)-u(A)\\); curva fechada ⇒ 0 |
| Rotacional | \\((R_y-Q_z,\\ P_z-R_x,\\ Q_x-P_y)\\) |
| Green | \\(\\oint_C P\\,dx+Q\\,dy=\\iint_D(Q_x-P_y)\\,dA\\) (anti-horário) |
| Polares | \\(dA=r\\,dr\\,d\\theta\\) |
| Esfera | \\((a\\cos v\\cos u,\\ a\\cos v\\sen u,\\ a\\sen v)\\), \\(\|\\vec n\|=a^2\\cos v\\) |
| Cilindro (eixo \\(z\\)) | \\((a\\cos u,\\ a\\sen u,\\ v)\\), \\(\|\\vec n\|=a\\) |
| Normal | \\(\\vec n=\\vec r_u\\times\\vec r_v\\); gráfico: \\((-f_x,-f_y,1)\\) |
| Superfície, escalar | \\(\\iint_S f\\,dS=\\iint_R f(\\vec r)\\,\|\\vec n\|\\,dA\\) |
| Área | \\(\\iint_R\|\\vec n\|\\,dA\\); gráfico: \\(\\sqrt{1+f_x^2+f_y^2}\\) |
| Fluxo | \\(\\pm\\iint_R\\vec F(\\vec r)\\cdot(\\vec r_u\\times\\vec r_v)\\,dA\\) |
| Gauss | \\(\\iint_S\\vec F\\cdot\\hat n\\,dS=\\iiint_T\\dvg\\vec F\\,dV\\) (S fechada) |
| Stokes | \\(\\oint_C\\vec F\\cdot d\\vec r=\\pm\\iint_R\\rot\\vec F\\cdot(\\vec r_u\\times\\vec r_v)\\,dA\\) |
| Integrais úteis | \\(\\int_0^{2\\pi}\\cos^2=\\int_0^{2\\pi}\\sen^2=\\pi\\); \\(\\int\_{-\\pi/2}^{\\pi/2}\\cos^3=\\tfrac43\\); \\(\\int r\\sqrt{1+kr^2}\\,dr=\\tfrac{(1+kr^2)^{3/2}}{3k}\\) |

Fonte: suas anotações de 24/09 a 05/11 e as listas da disciplina. Os exercícios marcados como "Extra" não estão nas listas e foram incluídos para treinar o mesmo raciocínio.