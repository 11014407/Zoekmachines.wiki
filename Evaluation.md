To evaluate our search engine, we made up four queries, each using different terms. Jop and Marijn then judged which of the ten returned items was relevant concerning their information need for each query. From this we computed the kappa measure, which was 0.4. This is a mediocre score. A possible explanation for this score is that the search engine was being evaluated based on boolean OR search, because of lack of time. However, we mostly would like to search with boolean AND search, because we would like multiple terms of our query to appear in the results.   

Here are our computations for the evaluation:

query : kritiek gemeente
information need: vragen over kritiek op een willekeurige gemeente
Pmarijn = 4/10
Pjop = 6/10
55 hits 

1 n | n        
2 r | r
3 r | n
4 n | r
5 r | r
6 n | n
7 n | r
8 n | n
9 n | r
10 r | r 

query: verpleegkundige zorg
information need: vragen over de status van verpleegkundigen in de zorg
Pmarijn = 4/10
Pjop = 6/10 
21 hits

1  r | r
2  n | r
3  n | n
4 r | r
5 n | n
6 r | r
7 n | n
8 n | n
9 r | r
10 n | r

query: universiteit studenten
information need: vragen over de verhouding tussen universiteiten en studenten
Pmarijn = 5/10
Pjop = 7/10

1 r | r
2 r | r
3 r | r
4 n | n
5 n | r
6 r | r
7  r | r
8 n | r
9 n | n
10 n | n

query: minister buitenland
information need: vragen die de minister van buitenlandse zaken betreffen
Pmarijn = 2/10
Pjop = 6/10

1 n | r
2 r | r 
3 n | n
4 n | r
5 n | r
6 n | n
7 n | n
8 n | n
9 r | r
10 n | r

Jop totaal ja: 25
Jop totaal nee: 15 

Marijn totaal ja: 15
Marijn totaal nee: 25

allebei ja: 14
allebei nee: 14

Jop ja Marijn nee: 11
Marijn ja Jop nee: 1

P(A) = 28/40  = 0.7
P(n) = (15+25)/(40+40)=40/80=0.5
P(r) = (25+15)/(40+40)=40/80=0.5
P(E)= P(n)^2+P(r)^2= 0.25+0.25=0.5

k = (P(A) − P(E))/(1 − P(E)) = (0.7-0.5)/(1-0.5)= 0.2/0.5=0.4