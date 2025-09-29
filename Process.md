Possible process suggested by chagpt:

A — Which Tabula Muris Senis data to use

Droplet (10x-like, 3′ bias): great for cell clustering, senescent cell detection via marker signatures, and per-cell RBP expression. Not suitable for full-length transcript fidelity (3′ only).

FACS / Smart-seq2 (full-length): lower cell numbers, full transcript coverage — best for evaluating transcript integrity, splice isoforms, mismatch/error rates, transcript completeness.

Bulk: depends on availability for certain tissues/timepoints — useful for validation/pseudobulk.

Use both: identify senescent populations with droplet (large N), then dig into fidelity with Smart-seq2 FACS data where available.

_avaliar o coverage entre as duas tecnicas_

B — UPPMAX practical options (download vs stream)

Recommended: download only the tissues/timepoints you need into /proj/uppmax2025-3-3/nobackup/TabulaMurisSenis_subset/.

Streaming: aws s3 cp --no-sign-request s3://czb-tabula-muris-senis/<path> - | zcat | tool — good for quick tests, not for heavy analysis.

C — Resource & storage recommendations (UPPMAX)

Put raw/derived data in /proj/uppmax2025-3-3/nobackup/ (temporary project space).

For droplet per tissue: estimate tens to a few hundred GB. For FACS/Smart-seq: smaller per sample but full-length BAMs can still be big.

For heavy jobs (alignment/quantification) use core or node partitions depending on memory/threads required.

--------------

selecionar um orgao

selectionar uma tecnica

correr pipelinne tradicional - scanpy

https://scanpy.readthedocs.io/en/stable/
