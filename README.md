graph TD
    subgraph Mạch Dao Động Pierce
        X1[XTAL<br>Thạch anh] --> N1_IN(IN);
        N1_OUT(OUT) --> C2 --o N1_IN;
        N1_IN --o C1 --o GNDA;
        N1_OUT --o GNDA;
        Rf --o N1_OUT;
        Rf --o N1_IN;

        subgraph Cổng Inverter (U1)
            N1_IN --|> N1( );
            N1 --> N1_OUT;
        end
    end

    GNDA[GND];

    style N1 fill:#fff,stroke:#333,stroke-width:2px
    style X1 fill:#eee,stroke:#333,stroke-width:2px
