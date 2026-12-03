# Hall matchings and the Sperner property in finite Coxeter complexes

**Andres Aguilera**, Independent Researcher, [ORCID 0009-0006-3160-0684](https://orcid.org/0009-0006-3160-0684).

We prove that between consecutive ranks of every finite irreducible Coxeter complex, the smaller rank can be matched into the larger one. Consequently the face poset is Sperner. We also prove these conclusions for the ordered colored partition complex of $G(p,1,n)$ for every $n\ge 1$ and integer $p\ge 2$. The proofs use local edge weights and a Poisson correction on an exchange chain. The correction yields normalized matching in a fixed-width window for sufficiently large rank, and exact finite certificates cover the remaining pairs. We give additional strong Sperner results for exceptional and small classical complexes and for six products of exceptional complexes, together with normalized matching bands in the three classical families.

- [Preprint](coxeter_sperner.pdf) and [LaTeX source](coxeter_sperner.tex)
- [Proof and replay audit](AUDIT.md) and [exact verification log](VERIFICATION.txt)
- [Version 1.0.0 and complete reproduction archive](https://github.com/andriuP6/coxeter-sperner/releases/tag/v1.0.0)

## Reproduce the checks

The release archive includes the paper, the input certificates, and all exact verifiers. Run these commands from a new directory.

```sh
curl -fLO https://github.com/andriuP6/coxeter-sperner/releases/download/v1.0.0/coxeter-sperner-v1.0.0.tar.gz
tar -xzf coxeter-sperner-v1.0.0.tar.gz
cd coxeter-sperner-v1.0.0
./reproduce.sh
```

The replay uses Bash, Python 3.9 or later and a C++20 compiler with `__uint128_t`. NumPy is optional. The archive README describes the requirements, build, and verification stages.
