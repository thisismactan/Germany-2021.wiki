For any election, quite apart from the problem of predicting what percentage of the vote each party will get is the problem of translating those percentages, once you do get them, to seat totals. In countries that use pure proportional systems (e.g. Israel, the Netherlands, Iceland) there's a direct correspondence between shares of the vote and seat totals, but in most this isn't the case, and in Germany&mdash;which does not fix the size of its parliament, the *Bundestag*, from election to election&mdash;the relationship is especially convoluted. Here I want to walk through exactly how the simulator, once it's already simulated vote shares at the national, state, and constituency level for each party, calculates the seat allotment to each party. 

This page can hopefully be a resource in the future not just for simulating German elections, but for anyone who just wants to understand how the seat allocation works, because it's surprisingly difficult to find Internet resources that go into detail on the arithmetic of the thing.

# Mixed-member proportionality
In designing an electoral system for their two-thirds of German territory, the Western Allies after World War II essentially invented, and then implemented for the new Federal Republic of Germany, **mixed-member proportional representation (MMPR)** for the Bundestag. MMPR is a two-layered system that gives voters local representation as in the constituency-based systems predominant in the Anglophone world, while also largely ensuring that the distribution of seats among the parties in the parliament closely reflects their shares of the vote in the election.

## How MMPR works in Germany
When you, a German voter, receive your ballot in a German election, you get two votes. The first vote (*erststimme*) is cast for any one of the candidates running in their local constituency, of which there are 299 distributed among the country's 16 states. In a given constituency, the winning candidate is simply the one who wins the most votes on this first ballot, with no majority requirement. Because each of these candidates is elected directly by the voters, each of these seats elected by the first vote is known as a "direct mandate" (*Direktmandat*).

The second vote (*zweitstimme*) is cast not for a candidate but for a political party. In each state, each party submits a list of candidates who stand for party-list seats; the parties are awarded party-list seats in such a way that the **total number of seats** they are awarded, including direct mandates, is roughly proportional to the number of second votes they receive. In order to be eligible for these party-list seats, a party must win *either* 5% of the total nationwide second votes cast *or* at least three direct mandates nationally. Second votes cast for parties that satisfy neither of these criteria are ignored when allocating party-list seats. It's these votes that ultimately determine how many seats each party will get in the Bundestag, so despite the name the "second" vote is no less important than the first.

### Calculating seat guarantees
Over the years Germany has changed its system of allocating seats based on the results of the second vote. Most recently, in 2008 Germany switched to the Webster/Sainte-Laguë method of allocating seats (known in the country by the name Sainte-Laguë/Schepers, but it's the same system), an iterative method. I'll walk through a seat allocation from the 2017 election in the state of Schleswig-Holstein, just to show how it works. Schleswig-Holstein awards 11 direct mandates based on first votes and 11 party-list seats based on the second vote, but for the calculation we will first pretend it awards all 22 of its seats based on the second vote. 

Here were the statewide results of the second vote for the six parties that were eligible for party-list seats. Since we haven't allocated any party-list seats so far, we'll consider all six parties to have zero seats to start with.

|Party   |Second votes|Seats|
|:-------|-----------:|----:|
|CDU     |     583,135|    0|
|SPD     |     399,505|    0|
|FDP     |     216,844|    0|
|Greens  |     205,471|    0|
|AfD     |     140,362|    0|
|Linke   |     124,678|    0|

To determine which party should receive the first seat, for each party we divide the number of second votes it received by one more than twice the number of seats it's so far been allocated to get the party's quotient (short formula: q = v / (2s + 1)). The party with the highest quotient is the one that is, at the moment, the most unrepresented, and so receives the first seat. In the above example, we calculate the following quotients:

|Party   |Second votes|Seats|Divisor|Quotient|
|:-------|-----------:|----:|------:|-------:|
|CDU     |     583,135|    0|      1| 583,135|
|SPD     |     399,505|    0|      1| 399,505|
|FDP     |     216,844|    0|      1| 216,844|
|Greens  |     205,471|    0|      1| 205,471|
|AfD     |     140,362|    0|      1| 140,362|
|Linke   |     124,678|    0|      1| 124,678|

The CDU has the highest quotient and thus receives the first seat, after which we recalculate the quotients with the new seat counts in mind:

|Party   |Second votes|Seats|Divisor|Quotient|
|:-------|-----------:|----:|------:|-------:|
|CDU     |     583,135|    1|      3| 194,378|
|SPD     |     399,505|    0|      1| 399,505|
|FDP     |     216,844|    0|      1| 216,844|
|Greens  |     205,471|    0|      1| 205,471|
|AfD     |     140,362|    0|      1| 140,362|
|Linke   |     124,678|    0|      1| 124,678|

Because the CDU quotient is now 583,135 / (2(1) + 1) = 194,378.3, the party with the highest quotient is now the SPD, which receives the next seat and gets its quotient recalculated:

|Party   |Second votes|Seats|Divisor|Quotient|
|:-------|-----------:|----:|------:|-------:|
|CDU     |     583,135|    1|      3| 194,378|
|SPD     |     399,505|    1|      3| 133,168|
|FDP     |     216,844|    0|      1| 216,844|
|Greens  |     205,471|    0|      1| 205,471|
|AfD     |     140,362|    0|      1| 140,362|
|Linke   |     124,678|    0|      1| 124,678|

This process is repeated, allocating one seat at a time and recalculating quotients under the new seat distribution, until all 22 seats have been allocated. The table we end up with looks like this:

|Party   |Second votes|Seats|Divisor|Quotient|
|:-------|-----------:|----:|------:|-------:|
|CDU     |     583,135|    8|     17|  34,302|
|SPD     |     399,505|    6|     13|  30,731|
|FDP     |     216,844|    3|      7|  30,978|
|Greens  |     205,471|    3|      7|  29,353|
|AfD     |     140,362|    2|      5|  28,072|
|Linke   |     124,678|    2|      5|  24,396|

So we get a seat allocation in Schleswig-Holstein of 8 seats to the CDU, 6 to the SPD, 3 to each of the FDP and Greens, and 2 to each of AfD and Linke. Similar calculations are performed separately in each of the other 15 states; the seat allocations they arrive at form a minimum seat guarantee for each party in each state. 

### Overhang and leveling seats
This is not the end, however. In performing this calculation we pretended that all 22 Schleswig-Holstein seats were awarded proportionally based on the second vote; in reality, only 11 are, with the other 11 being awarded to the winners of the first vote in the 11 constituencies of Schleswig-Holstein. The CDU won 10 of these direct mandates, and as this was already more seats than they were guaranteed by the party-list vote, the CDU received no additional party-list seats in Schleswig-Holstein.

Under MMPR the CDU still keeps all of those constituency seats; we simply say that they received two **overhang seats** in Schleswig-Holstein. Instead of further penalizing them in the party-list seat allocation, MMPR does further calculations. In general, because the CDU (along with its sister party in Bavaria, the CSU) won the first vote by a healthy margin nationwide, it won a disproportionately large number of direct mandates despite winning only 37% of the first votes nationally and thus received a lot of overhang seats. As such, even allocating the 299 party-list seats left the balance of seats disproportionately tilted toward the CDU/CSU, which ended this stage of the seat calculation with more than 38% of the seats even though they won less than 35% of the second votes cast for the six eligible parties. As a result, the German system awards **leveling seats** to the parties that are underrepresented relative to the most overrepresented party (which in this case was the CDU).

### Allocation of leveling seats
The degree to which a party is represented in the Bundestag can be quantified by dividing the number of second votes it received by the number of seats it has; the leveling step achieves proportionality by forcing all parties to have the same or extremely close values for this quotient. For reasons unclear to me, the procedure requires that to calculate the quotients we divide the number of second votes received nationwide not by the number of seats but by the number of seats minus 0.5. The difference is minor, but it's there.

|Party   |Second votes|Seats|Divisor| Quotient|
|:-------|-----------:|----:|------:|--------:|
|CDU/CSU |  15,317,344|  247|  246.5| 62,319.3|
|SPD     |   9,539,381|  133|  132.5| 71,995.3|
|AfD     |   5,878,115|   81|   80.5| 73,020.1|
|FDP     |   4,999,449|   65|   64.5| 77,510.8|
|Linke   |   4,297,270|   59|   58.5| 73,457.6|
|Greens  |   4,158,400|   57|   56.5| 73,600.0|

Since the CDU/CSU has the smallest quotient out of the six, we divide each party's number of second votes by the CDU/CSU quotient and round to the nearest integer to obtain the target number of seats for each party. The difference between that target number and the number of seats they have right now is the number of leveling seats the party is awarded. Note that, because of rounding and the peculiar choice of divisor when calculating the quotients, the most overrepresented party can lose a seat or two during leveling.

|Party   |Second votes|Seats pre-leveling| Quotient| Target seats| Leveling seats|
|:-------|-----------:|-----------------:|--------:|------------:|--------------:|
|CDU/CSU |  15,317,344|               247| 62,319.3|          246|             -1|
|SPD     |   9,539,381|               133| 71,995.3|          153|             20|
|AfD     |   5,878,115|                81| 73,020.1|           94|             13|
|FDP     |   4,999,449|                65| 77,510.8|           80|             15|
|Linke   |   4,297,270|                59| 73,457.6|           69|             10|
|Greens  |   4,158,400|                57| 73,600.0|           67|             10|

Now it remains to take each party's leveling seats and distribute them across the states. As with the initial party-list seat allocation, this is done proportionally using Webster/Sainte-Laguë, although this time rather than iteratively awarding seats to the party with the highest quotient in a state, we iteratively award seats to the state where a party's quotient is highest. (If a party is calculated to lose seats during leveling, we would iteratively take away seats from the state where their quotient was *lowest*.)

Taking the SPD as an example, their statewide second vote totals and pre-leveling seat allocation was as follows:

|State                 |SPD second votes|    Seats|Divisor| Quotient|
|:---------------------|---------------:|--------:|------:|--------:|
|Schleswig-Holstein    |         399,505|        5|     11| 36,318.6|
|Mecklenburg-Vorpommern|         139,689|        2|      5| 27,937.8|
|Hamburg               |         229,862|        5|     11| 20,896.5|
|Niedersachsen         |       1,275,172|       17|     35| 36,433.5|
|Bremen                |          88,944|        2|      5| 17,788.8|
|Brandenburg           |         261,822|        4|      9| 29,091.3|
|Sachsen-Anhalt        |         188,980|        3|      7| 26,997.1|
|Berlin                |         334,253|        5|     11| 30,386.6|
|Nordrhein-Westfalen   |       2,557,876|       35|     71| 36,026.4|
|Sachsen               |         261,105|        4|      9| 29,011.7|
|Hessen                |         788,427|       11|     23| 34,279.4|
|Thüringen             |         171,032|        2|      5| 34,206.4|
|Rheinland-Pfalz       |         570,518|        8|     17| 33,559.8|
|Bayern                |       1,130,931|       15|     31| 36,481.6|
|Baden-Württemberg     |         982,370|       13|     27| 36,384.1|
|Saarland              |         158,895|        2|      5| 31,779.0|

We would then award leveling seats one at a time to the state with the highest quotient and recalculate the quotients&mdash;the first SPD leveling seat would go to Bayern, the next to Niedersachsen, then Baden-Württemberg, and so on until all 20 leveling seats are exhausted, after which we would finally have the number of seats awarded to the SPD in each of the 16 states. Doing the same for the other five parties yields the allocation of seats across all states and parties.