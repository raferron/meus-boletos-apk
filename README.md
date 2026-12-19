# Meus Boletos 😂

*Nada que uns boletos não incentivem você a lutar e a conquistar cada vez mais.*

App simples para controlar as despesas do mês e ver quanto do seu dinheiro já está comprometido nos próximos meses. Funciona no **Windows** e no **Android**.

## Para que serve

- Lançar despesas **à vista**, **parceladas** e **fixas mensais** (aluguel, internet, assinaturas...).
- Ver a **projeção dos próximos 12 meses**: as parcelas e as contas fixas já entram nos meses certos.
- Cadastrar o salário e outras rendas, definir uma **meta de gastos** e acompanhar quanto sobra em cada mês.
- Ver os **gastos por categoria** e o andamento das **compras parceladas** (quanto falta e quando terminam).
- **Simular** antes de decidir ("e se eu comprar em 10x?" ou "e se eu antecipar parcelas?") sem mexer nos dados de verdade.

## Como funciona

O app não tem cadastro, conta nem servidor. Todos os lançamentos ficam num único arquivo, o `despesas.json`, guardado **no seu próprio aparelho ou na sua nuvem** (Google Drive, OneDrive...), numa pasta que você escolhe.

Se você guardar o arquivo numa pasta sincronizada, pode usar o mesmo arquivo no computador e no celular. Só evite lançar nos dois **ao mesmo tempo**, porque a última gravação vale.

## Segurança e privacidade

- **Seus dados não saem do seu controle.** O app não envia lançamentos para lugar nenhum: nem para este repositório, nem para o criador do app, nem para terceiros.
- **Senha opcional.** Com a senha, o arquivo é cifrado (AES-256-GCM) e ninguém consegue lê-lo sem ela, nem mesmo quem tiver acesso à sua pasta na nuvem.
- **Código de recuperação.** Ao criar a senha, o app mostra um código único para você guardar. Se esquecer a senha, é com ele que você entra de novo. Sem a senha e sem o código, não há como recuperar os dados.
- **Atualizações.** O app só procura versões novas neste repositório, que contém apenas os arquivos de instalação, sem código e sem dados de ninguém.
- **Instalador sem assinatura digital.** Por isso o Windows e o Android mostram avisos na instalação (veja abaixo). Baixe sempre por este repositório.

## Instalação

Baixe a versão mais recente em **[Releases](../../releases/latest)**.

**Windows:** baixe o `Instalar-Minhas-despesas-X.Y.Z.exe` e abra o arquivo. Se aparecer "O Windows protegeu o computador", clique em **Mais informações** e depois em **Executar assim mesmo**. Na primeira vez, escolha a pasta onde os dados vão ficar.

**Android:** baixe o `Meus-Boletos-X.Y.Z.apk` pelo celular, permita a instalação de apps desta fonte e toque em **Instalar**. Na primeira vez, toque em **Criar arquivo novo** e escolha onde guardar os dados, de preferência no seu Google Drive. Se você já usa o app no computador, toque em **Escolher o despesas.json** e selecione o arquivo que ele criou.

Depois de instalado, o app avisa quando houver versão nova: no Windows, basta reiniciar; no Android, toque em **Instalar** e confirme.

## Aviso

Projeto pessoal, oferecido como está, sem garantia.

**Backups:** o app do Windows cria, ao lado do `despesas.json`, a pasta `backups`. Nela fica uma cópia por dia de **como os dados estavam antes da primeira alteração daquele dia**, o que permite voltar atrás se algo for apagado por engano. A última versão está sempre no próprio `despesas.json`. O app do Android não faz backups. Se o arquivo estiver no Google Drive ou no OneDrive, a nuvem também guarda versões anteriores dele.
