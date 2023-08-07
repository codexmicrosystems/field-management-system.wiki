The network topology of our FMS implementation is pretty much exactly the same as the official FIRST one but with slightly different hardware. I suggest reading the FMS whitepaper if you would like to understand it more in depth. You can find that [here](https://fms-manual.readthedocs.io/en/latest/fms-whitepaper/fms-whitepaper.html).

```mermaid
flowchart TB
    subgraph Field Management System
        subgraph FCC[Field Control Cabinet]
        A[Field Switch]===B[Field Router]
        A===C[Field PLC]
        A===D[Field Access Point]
        A===G[Field Server]
        C===E[Field Stack Light]
        C===F[Field E-Stop]
        end
        subgraph RED_SCC[Red Station Control Cabinet]
        H[Red SCC Switch]===I[Red Remote I/O]
        H===P[Red Driver Station 1]
        H===Q[Red Driver Station 2]
        H===R[Red Driver Station 3]
        I===J[Red Stack Light 1]
        I===K[Red Stack Light 2]
        I===L[Red Stack Light 3]
        I===M[Red E-Stop 1]
        I===N[Red E-Stop 2]
        I===O[Red E-Stop 3]
        end
        subgraph BLUE_SCC[Blue Station Control Cabinet]
        S[Blue SCC Switch]===T[Blue Remote I/O]
        S===U[Blue Driver Station 1]
        S===V[Blue Driver Station 2]
        S===W[Blue Driver Station 3]
        T===X[Blue Stack Light 1]
        T===Y[Blue Stack Light 2]
        T===Z[Blue Stack Light 3]
        T===AA[Blue E-Stop 1]
        T===AB[Blue E-Stop 2]
        T===AC[Blue E-Stop 3]
        end
       A===H
       A===S
    end

    %% FCC Styles %%
    style FCC fill:#33ff99,stroke:#333,stroke-width:4px
    linkStyle 0 stroke:#55f4d0
    linkStyle 1 stroke:#55f4d0
    linkStyle 2 stroke:#55f4d0
    linkStyle 3 stroke:#55f4d0
    linkStyle 4 stroke:#f5df7c
    linkStyle 5 stroke:#f5df7c
    linkStyle 26 stroke:#55f4d0
    linkStyle 27 stroke:#55f4d0

    %% Red SCC Styles %%
    style RED_SCC fill:#ff3333,stroke:#333,stroke-width:4px
    linkStyle 6 stroke:#55f4d0
    linkStyle 7 stroke:#55f4d0
    linkStyle 8 stroke:#55f4d0
    linkStyle 9 stroke:#55f4d0
    linkStyle 10 stroke:#f5df7c
    linkStyle 11 stroke:#f5df7c
    linkStyle 12 stroke:#f5df7c
    linkStyle 13 stroke:#f5df7c
    linkStyle 14 stroke:#f5df7c
    linkStyle 15 stroke:#f5df7c

    %% Blue SCC Styles %%
    style BLUE_SCC fill:#3399ff,stroke:#333,stroke-width:4px
    linkStyle 16 stroke:#55f4d0
    linkStyle 17 stroke:#55f4d0
    linkStyle 18 stroke:#55f4d0
    linkStyle 19 stroke:#55f4d0
    linkStyle 20 stroke:#f5df7c
    linkStyle 21 stroke:#f5df7c
    linkStyle 22 stroke:#f5df7c
    linkStyle 23 stroke:#f5df7c
    linkStyle 24 stroke:#f5df7c
    linkStyle 25 stroke:#f5df7c
```