# The list Erdős–Nešetřil conjecture for large Ore-degree

**Qian Peng** (corresponding author, [qianpeng@student.unimelb.edu.au](mailto:qianpeng@student.unimelb.edu.au)) and **Peiwei Wu**

A strong edge coloring assigns different colors to any two edges that meet or have endpoints joined by an edge. The strong list chromatic index is the least list size that guarantees such a coloring for every assignment of edge lists.

For every integer $D=4a+r \ge 2\cdot 10^{1000000}$ with $0\le r\le 3$, the exact maximum of this index over finite simple graphs with $d(u)+d(v)\le D$ on every edge $uv$ is

$$
f_{\mathrm{Ore}}(D)=5a^2+2ar+\lfloor r^2/4\rfloor.
$$

There is no restriction on graph order or on the color universe. Taking $D=2\Delta$ gives the sharp maximum-degree bound $\Delta^2+\lfloor\Delta/2\rfloor^2$.

## Sharpness

Replace the vertices of a five-cycle by independent sets of the indicated sizes and join consecutive sets completely. Every two edges conflict, so identical lists with one fewer color fail.

| $r$ | Exact maximum | Cyclic part sizes |
|---|---|---|
| 0 | $5a^2$ | $(a,a,a,a,a)$ |
| 1 | $5a^2+2a$ | $(a+1,a,a,a,a)$ |
| 2 | $5a^2+4a+1$ | $(a+1,a+1,a,a,a)$ |
| 3 | $5a^2+6a+2$ | $(a+2,a+1,a,a,a)$ |

A reciprocal inequality detects nearly extremal strong cliques. The proof removes their five-part configurations and extends the coloring in reverse order using the minimum exterior degree charge on a deficient set of rows. On the remaining graph, a joint partial coloring and an ordering by local proportions allow separate reserves for hub and balanced edges. The hub assignments preserve enough choices at every waiting balanced edge.

## Files

- [`main.tex`](main.tex) contains the manuscript and its bibliography.
- `main.pdf` is the PDF build target for the manuscript.
- [`verify_exact_list_ore_en.py`](verify_exact_list_ore_en.py) contains the standalone verifier and its embedded certificate.
- [`CITATION.cff`](CITATION.cff) gives citation metadata.
- [`.zenodo.json`](.zenodo.json) gives deposit metadata.

## Verification

Run both commands from the repository root with Python 3 and its standard library.

```sh
python3 -W error -I -B verify_exact_list_ore_en.py
python3 -O -W error -I -B verify_exact_list_ore_en.py
```

Successful runs end in `PASS`. The verifier expands 118,950 residual coefficients in five blocks, enumerates 294,866 integral capacity profiles, checks rational margins and explicit examples, and rejects 59 parameter-mutation / invalid-input negative controls together with 6 witness regression rejections (65 total). The manuscript proves the general graph, probability and existence arguments.

## License

[Creative Commons Attribution 4.0 International (CC-BY-4.0)](https://creativecommons.org/licenses/by/4.0/). The reciprocal certificate and structural estimates adapt the [ordinary Ore-degree paper](https://doi.org/10.5281/zenodo.25128160). The list argument develops the [maximum-degree list paper](https://doi.org/10.5281/zenodo.25127746). Both are by Qian Peng and Peiwei Wu and are licensed under CC BY 4.0.
