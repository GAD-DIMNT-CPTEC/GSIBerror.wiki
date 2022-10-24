# Utilização do readDiag nas máquinas do CPTEC

## Na máquina Itapemirim

```
$ source /scripts/das/conda/envs/GSIBerror/bin/activate
$ export PYTHONPATH=/scripts/das/GSIBerror-1.0.0
```

## Na máquina Egeon

```
$ source /home/carlos.bastarz/miniconda3/envs/GSIBerror/bin/activate
$ export PYTHONPATH=/home/carlos.bastarz/GSIBerror-1.0.0
```

**Nota:** Em ambas as máquinas, os ambientes ainda não possuem o GSIBerror instalado, por isso ainda é necessário fazer o export da variável `PYTHONPATH`. A criação de um instalador para o pacote, será feita em uma outra tarefa.