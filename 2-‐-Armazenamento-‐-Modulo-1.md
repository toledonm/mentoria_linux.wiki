# Armazenamento de Dados.

### Tipos de Devices(Discos)

Os Discos(HDs ou NVMEs) podem ser utilizados e apresentados de diversas formas para um servidor.

O metodos mais classicos são Local e Storage Server, a diferença entre eles é o protocolo de comunicação, sendo o local scsi através de uma controladora scsi ou Fibra (Fiber Channel / FC) utilizado como meio de comunicação entre o storage e o servidor.

Alguns Storage como por exemplo NETAPP utilizando protocolo iSCSI, diferente da Fibra, é utilizada a propria rede (cabo utp) para a comunicação entre o storage e o servidor.

### Logical Volume Manager

O LVM é uma camada isolada do sistema operacional responsavel pelo encapisulamento de discos fisicos permitindo a criação de pools de disco, isto é, permitir que discos fisicos sejam agredados uns aos outros para somar seu espaço de armazenamento sem a necessidade de migração dos dados de um disco pequeno para um maior.

Ele contém 3 componentes principais.

### 1. Physical Volume (PV) – Volume Físico

Discos físicos ou partições preparadas para LVM.

Fornecem espaço para os VGs.

### 2. Volume Group (VG) – Grupo de Volumes

É a camada responsavel pela gerencia de volumes fisicos e lógicos. O Conjunto de PVs que formam um pool de armazenamento.

Gerencia e aloca espaço para os LVs.

### 3. Logical Volume (LV) – Volume Lógico

Partição virtual criada dentro do VG.

Funciona como um disco tradicional para armazenar arquivos e sistemas de arquivos.

## FileSystems

Um filesystem (sistema de arquivos) é a estrutura lógica usada para organizar e armazenar dados em um dispositivo de armazenamento, como discos rígidos, SSDs e pendrives. Ele define como os arquivos são nomeados, armazenados, organizados e acessados pelo sistema operacional.

Existem vários tipos de filesystems, cada um com suas vantagens e casos de uso específicos.

### ext4 (Fourth Extended Filesystem)

* Mais usado para servidores e desktops Linux.
* Suporta arquivos de até 16TB e sistemas de até 1EB.
* Melhor performance e confiabilidade que ext3.
* Journaling para recuperação rápida após falhas.


### XFS (Extend File System)

* Padrão no Red Hat Enterprise Linux (RHEL).
* Altamente escalável para grandes volumes de dados.
* Excelente performance para operações sequenciais.
* Suporta snapshots e alocação dinâmica.


### Btrfs (B-Tree File System)

* Avançado, com recursos modernos.
* Suporte nativo a snapshots e compressão.
* Melhor tolerância a falhas e recuperação de dados.
* Redimensionamento dinâmico de partições.

### NFS (Network File System)
* Para compartilhamento de arquivos em rede.
* Permite acesso remoto a arquivos como se estivessem locais.
* Utilizado em servidores corporativos e ambientes de virtualização.

## Para uso Corporativo

### GPFS (IBM General Parallel File System) – Agora Spectrum Scale
   Filesytem de alto desempenho para grandes volumes de dados.

* Armazenamento distribuído: Funciona em vários nós de um cluster.
* Baixa latência: Projetado para aplicações de alto desempenho, como HPC (High-Performance Computing).
* Failover e escalabilidade: Redundância e crescimento dinâmico.
* Suporte a snapshots e replicação.

   Exemplos de uso:
   
   Grandes data centers, análise de Big Data, ambientes de computação científica e inteligência artificial.

### GFS2 (Global File System 2) – Filesystem Clusterizado do Red Hat
   Filesystem compartilhado para ambientes de cluster.

* Acesso simultâneo a múltiplos nós: Suporta leitura e gravação concorrente.
* Alta disponibilidade: Integrado ao Pacemaker e Corosync para clusters redundantes.
* Journaling distribuído: Minimiza corrupção de dados em falhas.
* Suporte nativo no Red Hat Enterprise Linux (RHEL).

  Exemplos de uso:

  Servidores de banco de dados em cluster, armazenamento compartilhado em virtualização e ambientes empresariais críticos.

### ZFS (Zettabyte File System) – Filesystem com Gerenciamento de Volume
   Filesystem avançado com recursos integrados de RAID, snapshots e compressão.

* Resistente à corrupção de dados: Usa checksums avançados.
* Suporte a snapshots e replicação: Gerenciamento avançado de backup e recuperação.
* RAID nativo: Substitui hardware RAID (RAID-Z).
* Escalabilidade extrema: Suporta exabytes de armazenamento.

   Exemplos de uso:

   Servidores de armazenamento, bancos de dados, sistemas de backup e serviços de nuvem.


### Resumo e Comparação

Filesystem | Tipo | Características | Caso de Uso
-- | -- | -- | --
GPFS | Distribuído | Armazenamento em cluster de alto desempenho | HPC, Big Data, IA
GFS2 | Clusterizado | Acesso simultâneo por múltiplos servidores | Bancos de dados e virtualização
ZFS | Local/Rede | RAID embutido, snapshots, correção de erros | Storages, servidores de backup

# Armazenamento em Cloud ( AWS )

A Amazon Web Services (AWS) oferece diferentes tipos de armazenamento para atender a diversas necessidades, desde arquivos estáticos até bancos de dados de alto desempenho. Aqui estão os principais tipos:


### 1. Amazon S3 (Simple Storage Service) – Armazenamento de Objetos
   Armazenamento escalável para arquivos e objetos.

* Armazena dados em "buckets" com alta durabilidade (99,999999999%).
* Suporta diferentes classes de armazenamento (Standard, IA, Glacier).
* Ideal para backup, Big Data, sites estáticos e mídia.

  Exemplos de uso:

  Hospedagem de imagens e vídeos, logs de aplicativos, backup e recuperação.

### 2. Amazon EBS (Elastic Block Store) – Armazenamento em Bloco
   Discos virtuais para instâncias EC2.

* Armazena dados como um HD/SSD virtual conectado a uma máquina EC2.
* Tipos: gp3, io1/io2 (SSD), st1, sc1 (HDD) para diferentes cargas de trabalho.
* Permite snapshots para backup.

  Exemplos de uso:

  Bancos de dados em EC2, sistemas operacionais, aplicações críticas.

### 3. Amazon EFS (Elastic File System) – Armazenamento de Arquivos
   Sistema de arquivos compartilhado e escalável.

* Montado em várias instâncias EC2 ao mesmo tempo.
* Cresce e reduz automaticamente sem precisar de provisionamento.
* Ideal para microsserviços, análises de Big Data e aplicações distribuídas.

   Exemplos de uso:

   Compartilhamento de arquivos entre servidores, machine learning, aplicações web.

### 4. Amazon FSx – Armazenamento de Arquivos Especializado
   Oferece sistemas de arquivos otimizados.

* FSx for Windows File Server → Compartilhamento de arquivos para ambientes Windows.
* FSx for Lustre → Armazenamento de alto desempenho para computação pesada.

  Exemplos de uso:

  FSx for Windows → Servidores de arquivos corporativos.

  FSx for Lustre → Processamento de grandes datasets em IA/ML.

### 5. Amazon Glacier & Glacier Deep Archive – Arquivamento de Dados
  Armazenamento barato para longo prazo.

* Custo extremamente baixo.
* Projetado para retenção de dados, auditorias e backups de longo prazo.
* Requer tempo para recuperação (minutos a horas).

   Exemplos de uso:

   Arquivamento de logs, backups de anos anteriores, documentos fiscais.

### Resumo e Comparação

Serviço | Tipo | Melhor Uso
-- | -- | --
S3 | Objetos | Backup, sites estáticos, mídia, logs
EBS | Blocos | Discos para EC2 (bancos de dados, SO)
EFS | Arquivos | Compartilhamento entre múltiplos EC2s
FSx | Arquivos | Windows (FSx-W) ou HPC (FSx-Lustre)
Glacier | Arquivos | Arquivamento de longo prazo
