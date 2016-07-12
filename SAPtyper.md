# Requirements

SAPtyper requires blastn installed in your path.

# Usage

    > R
    > source('saptyper.R')
    > fnas<-list.files(pattern='fna')
    > saptyper(genomes=fnas,outfile='cfetus_sap.csv')

# Output

    genome  SAP
    cf1     A
    cf2     B
    cf3     A
    cf4     A/B
    cf5     A
    cf6     U
