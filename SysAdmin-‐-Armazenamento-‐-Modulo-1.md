Logical Volume Manager

O LVM é uma camada isolada do sistema operacional responsavel pelo encapisulamento de discos fisicos permitindo a criação de pools de disco, isto é, permitir que discos fisicos sejam agredados uns aos outros para somar seu espaço de armazenamento sem a necessidade de migração dos dados de um disco pequeno para um maior.

Ele contém 3 componentes principais.

1. Physical Volume (PV) – Volume Físico
O que é: Discos físicos ou partições preparadas para LVM.
Função: Fornecem espaço para os VGs.

2. Volume Group (VG) – Grupo de Volumes
O que é: É a camada responsavel pela gerencia de volumes fisicos e lógicos. O Conjunto de PVs que formam um pool de armazenamento.
Função: Gerencia e aloca espaço para os LVs.

3. Logical Volume (LV) – Volume Lógico
O que é: Partição virtual criada dentro do VG.
Função: Funciona como um disco tradicional para armazenar arquivos e sistemas de arquivos.

FileSystems

Um filesystem (sistema de arquivos) é a estrutura lógica usada para organizar e armazenar dados em um dispositivo de armazenamento, como discos rígidos, SSDs e pendrives. Ele define como os arquivos são nomeados, armazenados, organizados e acessados pelo sistema operacional.

Existem vários tipos de filesystems, cada um com suas vantagens e casos de uso específicos.

1. ext4 (Fourth Extended Filesystem)
📌 Mais usado para servidores e desktops Linux.
✔️ Suporta arquivos de até 16TB e sistemas de até 1EB.
✔️ Melhor performance e confiabilidade que ext3.
✔️ Journaling para recuperação rápida após falhas.

2. XFS (Extend File System)
📌 Padrão no Red Hat Enterprise Linux (RHEL).
✔️ Altamente escalável para grandes volumes de dados.
✔️ Excelente performance para operações sequenciais.
✔️ Suporta snapshots e alocação dinâmica.

3. Btrfs (B-Tree File System)
📌 Avançado, com recursos modernos.
✔️ Suporte nativo a snapshots e compressão.
✔️ Melhor tolerância a falhas e recuperação de dados.
✔️ Redimensionamento dinâmico de partições.

5. NFS (Network File System)
📌 Para compartilhamento de arquivos em rede.
✔️ Permite acesso remoto a arquivos como se estivessem locais.
✔️ Utilizado em servidores corporativos e ambientes de virtualização.

Usos Corporativos, GPFS, GFS2, ZFS

1. GPFS (IBM General Parallel File System) – Agora Spectrum Scale
📌 Filesytem de alto desempenho para grandes volumes de dados.

✔️ Armazenamento distribuído: Funciona em vários nós de um cluster.
✔️ Baixa latência: Projetado para aplicações de alto desempenho, como HPC (High-Performance Computing).
✔️ Failover e escalabilidade: Redundância e crescimento dinâmico.
✔️ Suporte a snapshots e replicação.

📌 Exemplos de uso:
🔹 Grandes data centers, análise de Big Data, ambientes de computação científica e inteligência artificial.

2. GFS2 (Global File System 2) – Filesystem Clusterizado do Red Hat
📌 Filesystem compartilhado para ambientes de cluster.

✔️ Acesso simultâneo a múltiplos nós: Suporta leitura e gravação concorrente.
✔️ Alta disponibilidade: Integrado ao Pacemaker e Corosync para clusters redundantes.
✔️ Journaling distribuído: Minimiza corrupção de dados em falhas.
✔️ Suporte nativo no Red Hat Enterprise Linux (RHEL).

📌 Exemplos de uso:
🔹 Servidores de banco de dados em cluster, armazenamento compartilhado em virtualização e ambientes empresariais críticos.

3. ZFS (Zettabyte File System) – Filesystem com Gerenciamento de Volume
📌 Filesystem avançado com recursos integrados de RAID, snapshots e compressão.

✔️ Resistente à corrupção de dados: Usa checksums avançados.
✔️ Suporte a snapshots e replicação: Gerenciamento avançado de backup e recuperação.
✔️ RAID nativo: Substitui hardware RAID (RAID-Z).
✔️ Escalabilidade extrema: Suporta exabytes de armazenamento.

📌 Exemplos de uso:
🔹 Servidores de armazenamento, bancos de dados, sistemas de backup e serviços de nuvem.

``
<html>
<body>
<!--StartFragment-->
Filesystem | Tipo | Características | Caso de Uso
-- | -- | -- | --
GPFS | Distribuído | Armazenamento em cluster de alto desempenho | HPC, Big Data, IA
GFS2 | Clusterizado | Acesso simultâneo por múltiplos servidores | Bancos de dados e virtualização
ZFS | Local/Rede | RAID embutido, snapshots, correção de erros | Storages, servidores de backup

<!--EndFragment-->
</body>
</html>
``