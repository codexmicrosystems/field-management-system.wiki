The network topology of our FMS implementation is pretty much exactly the same as the official FIRST one but with slightly different hardware. I suggest reading the FMS whitepaper if you would like to understand it more in depth. You can find that [here](https://fms-manual.readthedocs.io/en/latest/fms-whitepaper/fms-whitepaper.html).

```mermaid
flowchart TB
    subgraph FMS[Field Management System]
        subgraph FCC[Field Control Cabinet]
        A(Field Switch)===B(Field Router)
        A===C(Field PLC)
        A===D(Field Access Point)
        A===G(Field Server)
        C===E(Field Stack Light)
        C===F(Field E-Stop)
        end
        subgraph RED_SCC[Red Station Control Cabinet]
        H(Red SCC Switch)===I(Red Remote I/O)
        H===P(Red Driver Station 1)
        H===Q(Red Driver Station 2)
        H===R(Red Driver Station 3)
        I===J(Red Stack Light 1)
        I===K(Red Stack Light 2)
        I===L(Red Stack Light 3)
        I===M(Red E-Stop 1)
        I===N(Red E-Stop 2)
        I===O(Red E-Stop 3)
        end
        subgraph BLUE_SCC[Blue Station Control Cabinet]
        S(Blue SCC Switch)===T(Blue Remote I/O)
        S===U(Blue Driver Station 1)
        S===V(Blue Driver Station 2)
        S===W(Blue Driver Station 3)
        T===X(Blue Stack Light 1)
        T===Y(Blue Stack Light 2)
        T===Z(Blue Stack Light 3)
        T===AA(Blue E-Stop 1)
        T===AB(Blue E-Stop 2)
        T===AC(Blue E-Stop 3)
        end
       A===H
       A===S
    end

    %% FMS Styles %%
    style FMS fill:#d3d3d3,stroke:#333,stroke-width:4px,color:#333

    %% FCC Styles %%
    style FCC fill:#bcf5bc,stroke:#333,stroke-width:4px,color:#333
    linkStyle 0 stroke:#0aa582
    linkStyle 1 stroke:#0aa582
    linkStyle 2 stroke:#0aa582
    linkStyle 3 stroke:#0aa582
    linkStyle 4 stroke:#f0ce35
    linkStyle 5 stroke:#f0ce35
    linkStyle 26 stroke:#0aa582
    linkStyle 27 stroke:#0aa582
    %% Red SCC Styles %%
    style RED_SCC fill:#ff9a9a,stroke:#333,stroke-width:4px,color:#333
    linkStyle 6 stroke:#0aa582
    linkStyle 7 stroke:#0aa582
    linkStyle 8 stroke:#0aa582
    linkStyle 9 stroke:#0aa582
    linkStyle 10 stroke:#f0ce35
    linkStyle 11 stroke:#f0ce35
    linkStyle 12 stroke:#f0ce35
    linkStyle 13 stroke:#f0ce35
    linkStyle 14 stroke:#f0ce35
    linkStyle 15 stroke:#f0ce35

    %% Blue SCC Styles %%
    style BLUE_SCC fill:#add8e6,stroke:#333,stroke-width:4px,color:#333
    linkStyle 16 stroke:#0aa582
    linkStyle 17 stroke:#0aa582
    linkStyle 18 stroke:#0aa582
    linkStyle 19 stroke:#0aa582
    linkStyle 20 stroke:#f0ce35
    linkStyle 21 stroke:#f0ce35
    linkStyle 22 stroke:#f0ce35
    linkStyle 23 stroke:#f0ce35
    linkStyle 24 stroke:#f0ce35
    linkStyle 25 stroke:#f0ce35
```