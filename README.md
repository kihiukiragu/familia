> [!NOTE]
> This is an on-going process. Kindly assist to complete and correct this tree

# Mbari ya Kihiu - Family Tree

```mermaid

flowchart TD
    GreatGreatGrandDad("Kihiu (Original) from Kirinyaga (escaped to Gakindu from nearby village after being accused of killing someone!!!)")
    GreatGreatGrandMum("Kabura Original")
    GreatGrandDad("Itume (had several wives)")
    GreatGrandMum("Wangeci wife of Itume (Great-GrandMa)- had a sister called Wanjugu - Mum to Mrs Kanyago. Also brother called Charles Kamau")
    GreatGrandStepMum1("Waruguguru")
    GreatGrandStepMum2("Gacore")
    GreatGrandStepMum3("Kigumo (from Murang'a)")
    GrandDad("Kihiu wa Itume - Norman")
    GrandDadSister("Kabura - had no children")
    Uncle1(""Ngure Kihiu)
    Auntie1("Wangeci Njakai")
    Auntie2("Njoki Gacogi")
    Mum("Kabura Kiragu")
    Uncle2("Waithaka Kihiu")
    Uncle3("Muturi Kihiu")
    Auntie3("Wahura Kihiu")
    Uncle1Son("Eric Kihiu")
    Uncle1Daughter("Mugure Kihiu")
    Auntie1Daughter1("Wangui Njakai")
    Auntie1Son1("Maina Njakai")
    Auntie1Son2("Ndirangu Njakai")
    Auntie1Son3("Mukundi Njakai")
    Auntie1Son4("Ngure Njakai")
    Auntie1Daughter2("Mugure Njakai")
    Auntie1Daughter3("Wahito Njakai")
    Auntie1Son5("Karuhi Njakai")
    Auntie2Son1("Wambugu Gacogi")
    Auntie2Son2("Kihiu Gacogi")
    Auntie2Son3("Kanyari Gacogi")    
    Auntie2Daughter1("Mugure Gacogi")
    Auntie2Daughter2("Daina Gacogi")
    Auntie2Son4("Ngure Gacogi")
    MumDaughter1("Wacu Kiragu")
    MumSon1("Njguna Kiragu")
    MumSon2("Kihiu Kiragu")
    MumDaughter2("Mugure Kiragu")
    Uncle3Son1("Kihiu Muturi")
    Uncle3Daughter1("Wangeci Muturi")
    Uncle3Daughter2("Mugure Muturi")
    Auntie3Daughter1("Beatrice Mugure")
    Auntie3Son1("Edwin Kihiu")
    Auntie3Son2("Morris Muriuki")
    Auntie3Daughter1("Faith Wakonyo")

    %% -- GrandDad's half siblings
    GrandDadHalfBrother("Kihiu - Baba Wilson Ndirangu")

    subgraph GreatGreatGrandParents["BEGINNING: Great Great Grand Parents"]
        direction LR
        GreatGreatGrandDad === GreatGreatGrandMum
    end

    subgraph GreatGrandParents["Great Grand Parents"]
        direction LR
        GreatGrandDad === GreatGrandMum 
        GreatGrandDad === GreatGreatGrandParentsCoWives
    end

    subgraph GreatGreatGrandParentsCoWives["Co-wives of Itume"]
        direction RL
        GreatGrandStepMum1
        GreatGrandStepMum2
        GreatGrandStepMum3
    end

    subgraph GrandParentSiblings["Grand Dad & his siblings"]
        direction RL
        GrandDad
        GrandDadSister
    end
    
    subgraph GrandParentHalfSiblings["Grand Dad's half siblings"]
        direction RL
        GrandDadHalfBrother
    end

    subgraph UnclesAunts["Uncles & Aunties"]
        direction LR
        Uncle1
        Auntie1
        Auntie2
        Mum
        Uncle2
        Uncle3
        Auntie3
    end

    subgraph Uncle1Family["Ngure Kihiu"]
        direction LR
        Uncle1Son
        Uncle1Daughter
    end

    subgraph Auntie1Family["Wangeci Njakai"]
        direction LR
        Auntie1Daughter1
        Auntie1Son1
        Auntie1Son2
        Auntie1Son3
        Auntie1Son4
        Auntie1Daughter2
        Auntie1Daughter3
        Auntie1Son5
    end

    subgraph Auntie2Family["Njoki Gacogi Family"]
        direction LR
        Auntie2Son1
        Auntie2Son2
        Auntie2Daughter1
        Auntie2Daughter2
        Auntie2Son3
        Auntie2Son4
    end

    subgraph MumFamily["Kabura Kiragu Family"]
        direction LR
        MumDaughter1
        MumSon1
        MumSon2
        MumDaughter2
    end

    subgraph Auntie3Family["Wahurra Kihiu Family"]
        direction LR
        Auntie3Daughter1
        Auntie3Son1
        Auntie3Son2
        Auntie3Daughter1
    end

    subgraph Uncle3Family["Muturi Kihiu Family"]
        direction LR
        Uncle3Son1
        Uncle3Daughter1
        Uncle3Daughter2
    end

    GreatGreatGrandParents --> GreatGrandParents
    GreatGrandParents --> GrandParentSiblings
    GreatGrandStepMum1 --> GrandParentHalfSiblings
    GreatGrandMum --> GrandDad
    GrandDad --> UnclesAunts
    Uncle1 --> Uncle1Family
    Auntie1 --> Auntie1Family
    Auntie2 --> Auntie2Family
    Mum --> MumFamily
    Auntie3 --> Auntie3Family
    Uncle3 --> Uncle3Family
```
