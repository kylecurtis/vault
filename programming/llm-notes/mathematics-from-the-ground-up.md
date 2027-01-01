# Mathematics from the Ground Up

> [!info]
> Generated with ChatGPT Astra 6.3 (Medium)
>
> *From arithmetic to calculus, probability and the mathematics of learning*

<br/>

## How to read this book

You can begin with a pencil, paper and a little time. The first chapter starts with the meaning of a digit. Later chapters use the same ideas of grouping, measuring and undoing operations to explain unfamiliar equations.

Each chapter has a stopping point. Read the explanation, then follow the worked example **one line at a time**. Before looking at the next line, try to say what would be useful to do and why.

At the end of each chapter, **Practice** opens a few optional problems. Each answer has its own fold. In Obsidian, use Reading view to keep the answers hidden. You can leave every practice section closed and read straight through.

If you get stuck, mark the first line where the reasoning stops making sense. Was a number replaced by something equal? Did both sides of an equation change? Did a word change the group being counted? These questions often locate the missing step.

The main symbols are introduced as they appear. A reference at the back gives their names and how to read them aloud. There is no timetable.

# Part I · Numbers and algebra

## 1 · Reading numbers and operations

The digit 3 appears twice in thirty-three. The first 3 contributes thirty. The second contributes three. This is the central idea of **place value**. A digit tells you how many units you have, and its position tells you the size of each unit.

### What the decimal point does

Moving one place left makes the unit ten times larger. Moving right divides it by ten. The decimal point fixes where the ones end and the tenths begin.

| Hundreds | Tens | Ones | Tenths | Hundredths |
|---:|---:|---:|---:|---:|
| 3 | 0 | 5 | 2 | 4 |
| 300 | 0 | 5 | 0.2 | 0.04 |

Those contributions describe one number.

$$
305.24=300+5+0.2+0.04
$$

The equals sign means the expressions on either side have the **same value**. Reading an equation from right to left is just as legitimate. That fact will let us rearrange equations later.

### Comparing two numbers

Line up the decimal points. Compare places from left to right. The first unequal place decides which number is greater. A trailing zero after the decimal changes the way we write the amount without changing the amount.

$$
0.6=0.60>0.57
$$

Read the last part as “sixty hundredths is greater than fifty-seven hundredths.” The smaller end of the symbol points toward the smaller number. The symbols $\le$ and $\ge$ allow equality as well. For example, “at most 5” includes 5.

### Choose the operation by its meaning

Addition joins amounts. Subtraction finds a difference or removes an amount. Multiplication can count equal groups. Division can ask either how many groups fit or how much each group receives.

| Question about 12 objects | Calculation | What the answer counts |
|---|---|---|
| Make groups of 3 | $12\div3=4$ | Groups |
| Share among 3 people | $12\div3=4$ | Objects per person |

Parentheses identify a group that must be evaluated together. In an ordinary expression, evaluate grouped parts first, then powers, then multiplication and division from left to right, then addition and subtraction from left to right. A power such as $3^2$ simply means $3\times3$.

### Worked example · One change in wording changes the calculation

Three envelopes contain eight photographs each. Two photographs are removed from **each** envelope. How many remain altogether?

**Step 1.** Identify the repeating unit. Each envelope starts with eight and loses two.

$$
8-2=6
$$

**Step 2.** Count the three equal groups of remaining photographs.

$$
3\times(8-2)=3\times6=18
$$

**Step 3.** Check by counting the losses separately. Six photographs were removed in all.

$$
3\times8-3\times2=24-6=18
$$

**Check your reasoning.** If only two photographs had been removed from the entire collection, the answer would have been 22. Parentheses preserve the meaning of “each.”

### Below zero

A negative number has a position to the left of zero. Adding a positive amount moves right. Adding a negative amount moves left. Subtraction reverses the movement that addition would make.

| Start | Operation | Movement | Finish |
|---:|---|---|---:|
| $-2$ | Add 3 | Three right | 1 |
| $-2$ | Add $-3$ | Three left | $-5$ |
| $-2$ | Subtract $-3$ | Undo three left | 1 |

The sign rule for multiplication also follows a pattern. As the first factor decreases by one, the product below increases by three. Continuing that pattern across zero explains why multiplying two negative numbers gives a positive product.

| First factor | 2 | 1 | 0 | −1 | −2 |
|---|---:|---:|---:|---:|---:|
| Product with $-3$ | −6 | −3 | 0 | 3 | 6 |

> [!question]- Practice · 3 problems to try on your own
>
> **1.** Write 47.06 as a sum of place values. Which is larger, 0.6 or 0.57?
>
> > [!success]- Show solution 1
> > There are four tens, seven ones, zero tenths and six hundredths.
> >
> > $47.06=40+7+6/100$.
> >
> > Write $0.6=0.60$.
> >
> > Sixty hundredths exceeds fifty-seven, so $0.6>0.57$.
>
> **2.** Evaluate $24\div4\times2$ and $24\div(4\times2)$. Why does order matter?
>
> > [!success]- Show solution 2
> > The first gives $6\times2=12$.
> >
> > The second gives $24\div8=3$.
> >
> > The denominator of the second expression is the entire product.
>
> **3.** Calculate $-2-(-5)$ and $(-2)(-5)$. For a prediction of 12 and a true value of 9, find the signed error using prediction minus truth.
>
> > [!success]- Show solution 3
> > Subtracting $-5$ moves five places to the right from $-2$. This gives 3.
> >
> > Both factors in the product are negative, so the sign is positive. Its magnitude is $2\times5=10$.
> >
> > The signed error is $12-9=+3$. The positive sign tells us the prediction is too high.

## 2 · Fractions, ratios and percentages

A fraction answers two questions. How large is one piece? How many of those pieces do we have?

In $\frac34$, the **denominator** 4 divides one whole into four equal pieces. The **numerator** 3 counts three of them. The fraction bar also means division. A zero denominator would require dividing by zero, which has no defined result.

### Why equivalent fractions work

Imagine cutting each quarter into two smaller pieces. The three shaded quarters become six shaded eighths. The shaded length stays the same.

| Division of the same strip | Shaded | Unshaded | Fraction |
|---|---|---|---|
| Four equal parts | ■■ ■■ ■■ | □□ | $3/4$ |
| Eight equal parts | ■ ■ ■ ■ ■ ■ | □ □ | $6/8$ |

Multiplying top and bottom by the same nonzero number multiplies the fraction by one. Dividing out a factor they share reverses the move.

$$
\frac34\times\frac22=\frac68
$$

A **factor** divides a whole number exactly. A **multiple** is what you get by multiplying a number by a whole number. These ideas help us find a common unit.

### Worked example · Adding two different sizes of piece

You walked half a mile before breakfast and a third of a mile afterward. How far did you walk?

$$
\frac12+\frac13
$$

**Step 1.** Find a size of piece that works for both. The multiples of 2 begin 2, 4, 6. The multiples of 3 begin 3, 6. Both groups can be expressed in sixths.

**Step 2.** Rewrite both fractions without changing their lengths.

$$
\frac12=\frac{1\times3}{2\times3}=\frac36\qquad \frac13=\frac{1\times2}{3\times2}=\frac26
$$

**Step 3.** Count the sixths. The denominator stays six because it still names the size of the piece.

$$
\frac36+\frac26=\boxed{\frac56}
$$

**Check your reasoning.** The answer should be larger than one half but smaller than a whole mile. Five sixths passes both checks. Adding the denominators would have given $2/5$, less than the first walk alone.

### Multiplying and dividing fractions

Taking half **of** two thirds divides the two shaded thirds into two equal shares. Each share is one third.

$$
\frac12\times\frac23=\frac{1\times2}{2\times3}=\frac26=\frac13
$$

Division asks how many copies fit. For example, three quarters contains one and a half copies of one half. You can show that by measuring both amounts in quarters.

$$
\frac34\div\frac12=\frac34\div\frac24=\frac32
$$

The general shortcut is to multiply by the reciprocal of the divisor. It works because multiplying **both** quantities by that reciprocal makes the divisor one.

$$
\frac{\frac34}{\frac12}=\frac{\frac34\times2}{\frac12\times2}=\frac32
$$

### Choosing the whole in a percentage

A percentage counts parts per hundred. A ratio compares two amounts. A rate compares quantities with units, such as kilometers per hour. When reading “what percentage,” first identify the group that counts as the entire hundred percent.

$$
\frac34=\frac{75}{100}=0.75=75\%
$$

### Worked example · Combining unequal groups

A person identifies 8 of 10 photographs correctly in one set and 18 of 30 in another. What percentage of **all the photographs** did they identify correctly?

**Step 1.** Count the successes and the opportunities separately.

$$
\text{Correct}=8+18=26\qquad\text{Total}=10+30=40
$$

**Step 2.** Divide successes by opportunities. Reducing the fraction is optional.

$$
\frac{26}{40}=\frac{13}{20}=\frac{65}{100}=65\%
$$

**Step 3.** Compare that with giving the two sets equal importance.

$$
\frac{80\%+60\%}{2}=70\%
$$

**Check your reasoning.** The larger group contributes three times as many photographs. The combined result, 65%, lies closer to its score of 60%. The 70% answer would describe the average of the two set scores.

The **mean** of a list is the total divided by the number of entries. If you know a group's mean and size, multiplying them recovers its total. This is the key to combining means without keeping the original list.

When a percentage changes, distinguish the difference in **percentage points** from the change relative to the starting value. A move from 40% to 50% gains 10 points. Compared with the initial 40, that gain is $10/40=25\%$.

> [!question]- Practice · 3 problems to try on your own
>
> **1.** Convert $7/20$ to a percentage. How many quarter-sized pieces fit in $3/2$?
>
> > [!success]- Show solution 1
> > Multiply numerator and denominator by five to get $35/100=35\%$.
> >
> > Division by a nonzero fraction multiplies by its reciprocal, so $(3/2)/(1/4)=(3/2)\times4=6$.
> >
> > Check that six quarters make one and a half.
>
> **2.** A model labels 120 clips in 30 seconds. At the same rate, how long for 500? Accuracy rises from 60% to 75%. Find the percentage-point and relative increases.
>
> > [!success]- Show solution 2
> > The rate is $120/30=4$ clips per second.
> >
> > Time is $500/4=125$ seconds.
> >
> > The gain is 15 percentage points.
> >
> > Relative to the old value it is $15/60=25\%$.
>
> **3.** Two batches have means 2 and 5 and sizes 3 and 6. Find the mean across all examples.
>
> > [!success]- Show solution 3
> > Recover totals $2(3)=6$ and $5(6)=30$.
> >
> > Divide 36 by 9 to get 4.

## 3 · Powers, roots and the size of a number

Multiplication makes repeated addition compact. Powers do the same for repeated multiplication. The small raised number tells you how many copies of the base to multiply.

$$
2^4=2\times2\times2\times2=16
$$

### Discovering the exponent rules

Two products of the same base can be joined by counting factors. Dividing such products cancels matching factors.

$$
3^2\cdot3^3=(3\cdot3)(3\cdot3\cdot3)=3^5
$$

$$
\frac{3^5}{3^2}=\frac{3\cdot3\cdot3\cdot3\cdot3}{3\cdot3}=3^3
$$

The centered dot means multiplication. A power raised to another whole power makes groups of factors, so the exponents multiply. For example $(2^3)^2=2^3\cdot2^3=2^6$.

### Crossing zero

Divide by two each time you move one column right.

| Exponent | 3 | 2 | 1 | 0 | −1 | −2 | −3 |
|---|---:|---:|---:|---:|---:|---:|---:|
| Power of two | 8 | 4 | 2 | 1 | $1/2$ | $1/4$ | $1/8$ |

For any nonzero base $a$, the rules give $a^0=1$ and $a^{-n}=1/a^n$. A negative exponent asks for a reciprocal. Parentheses tell you whether a minus sign belongs to the base.

$$
(-3)^2=(-3)(-3)=9\qquad -3^2=-(3\times3)=-9
$$

### Undoing a power

A square root reverses squaring for nonnegative numbers. $\sqrt{25}$ designates the nonnegative root 5. The equation $x^2=25$ has both 5 and $-5$ as solutions.

A cube root reverses cubing and can accept a negative input. For a positive base, fractional powers give a compact way to write roots. The denominator names the root and the numerator names the power.

$$
16^{1/2}=\sqrt{16}=4\qquad 8^{2/3}=(\sqrt[3]8)^2=2^2=4
$$

A factor divides a whole number exactly. A multiple is a whole-number product.

A prime is an integer greater than one with only 1 and itself as positive factors.

Every whole number greater than one can be broken into prime factors. For example $12=2\times2\times3$. Pairing identical factors exposes whole squares hiding under a root.

### Worked example · Simplifying a square root

Express $\sqrt{48}$ exactly using a smaller square root. Then estimate its size.

**Step 1.** Find a whole square that divides 48.

$$
48=16\times3=4^2\times3
$$

**Step 2.** For nonnegative factors, the root of a product is the product of the roots.

$$
\sqrt{48}=\sqrt{16}\sqrt3=\boxed{4\sqrt3}
$$

**Step 3.** Check the magnitude against nearby whole squares.

$$
36<48<49\quad\Longrightarrow\quad6<\sqrt{48}<7
$$

**Check your reasoning.** Squaring the simplified answer gives $16\times3=48$. An estimate of 6.93 fits the bounds, but $4\sqrt3$ retains the exact value.

### Scientific notation

Write a nonzero quantity as a number of magnitude at least one and less than ten times a power of ten. A positive exponent moves the decimal right, a negative one left.

$$
0.00032=3.2\times10^{-4}\qquad 32000=3.2\times10^4
$$

The exponent tells how far the decimal point moves when reconstructing the original number. When multiplying, multiply the leading numbers and add the exponents. If the leading result reaches ten, move the decimal once more and adjust the exponent.

> [!question]- Practice · 3 problems to try on your own
>
> **1.** Evaluate $3^2\times3^3$, $(-3)^2$ and $-3^2$. What fraction is $2^{-4}$?
>
> > [!success]- Show solution 1
> > The product is $3^5=243$.
> >
> > Parentheses give $(-3)(-3)=9$.
> >
> > Without them the minus applies after squaring, giving $-9$.
> >
> > Finally $2^{-4}=1/16$.
>
> **2.** Simplify $\sqrt{72}$ by taking out a square factor. Is $\sqrt{9+16}=\sqrt9+\sqrt{16}$?
>
> > [!success]- Show solution 2
> > $72=36\times2$, so $\sqrt{72}=6\sqrt2$.
> >
> > The proposed equality gives $5=3+4$, which is false.
> >
> > Roots distribute over products of nonnegative numbers, generally not over sums.
>
> **3.** Write 0.000025 in scientific notation. Multiply it by $4\times10^6$.
>
> > [!success]- Show solution 3
> > $0.000025=2.5\times10^{-5}$.
> >
> > Multiply the leading values to get 10 and add the exponents to get 1.
> >
> > Then $10\times10^1=100$.

## 4 · Distance, precision and units

The temperature change from 8 degrees to 5 degrees is negative three degrees. The size of the change is three degrees. The first answer keeps the direction. The second keeps only the distance.

### Absolute value

$|x|$ measures the distance from $x$ to zero. Distance between two numbers is $|a-b|$.

Swapping the two arguments changes the sign inside but leaves distance unchanged.

The two locations exactly two units from 5 are 3 and 7. The bars let one statement describe both locations.

$$
|x-5|=2\quad\Longleftrightarrow\quad x-5=2\ \text{or}\ x-5=-2
$$

The double arrow means each side implies the other. Replacing equality by “at most” includes every location in between.

$$
|x-5|\le2\quad\Longleftrightarrow\quad3\le x\le7
$$

### How precise is a measurement?

Rounding keeps a limited number of digits. Absolute error is $|\text{estimate}-\text{reference}|$. Relative error divides that by the magnitude of a nonzero reference.

Keep extra digits until the final calculation.

When rounding to a place, look at the next digit. Below five, keep the chosen digit. Above five, increase it by one, carrying if necessary. At an exact halfway case conventions differ. For these positive examples, round a halfway value upward.

### Worked example · Comparing two measurements

Two measurements are each off by 2 cm. One object is actually 10 cm long, the other 200 cm long. How large is each error relative to the object?

**Step 1.** Write each error as a fraction of a known length. The units cancel.

$$
\frac{2\ \mathrm{cm}}{10\ \mathrm{cm}}=\frac15\qquad \frac{2\ \mathrm{cm}}{200\ \mathrm{cm}}=\frac1{100}
$$

**Step 2.** Convert each fraction to hundredths.

$$
\frac15=20\%\qquad\frac1{100}=1\%
$$

**Check your reasoning.** The absolute errors are equal. The first relative error is twenty times the second. If the reference were zero, only an absolute comparison would make sense.

### Carry units through calculations

Carry units through arithmetic.

Multiplying by a conversion ratio equal to one changes the units without changing the quantity. Cancel identical units above and below the fraction bar.

Add only quantities with compatible units.

To convert 90 kilometers per hour to meters per second, arrange conversion ratios so kilometers and hours cancel.

$$
90\frac{\mathrm{km}}{\mathrm h}\times\frac{1000\,\mathrm m}{1\,\mathrm{km}}\times\frac{1\,\mathrm h}{3600\,\mathrm s}=25\frac{\mathrm m}{\mathrm s}
$$

For data measurements, a byte is a group of eight bits. One mebibyte (MiB) means $2^{20}$ bytes, while one megabyte (MB) means $10^6$ bytes.

> [!question]- Practice · 3 problems to try on your own
>
> **1.** Solve $|x-4|=3$. Which predictions are within 0.5 of 10, including the endpoints?
>
> > [!success]- Show solution 1
> > Move three left or right from 4 to get 1 or 7.
> >
> > The inequality $|x-10|\le0.5$ gives $9.5\le x\le10.5$.
>
> **2.** Approximate 2.50 by 2.45. Find absolute and relative error. Why is relative error awkward at zero?
>
> > [!success]- Show solution 2
> > Absolute error $|2.45-2.50|=0.05$.
> >
> > Relative error $0.05/2.50=0.02=2\%$.
> >
> > A zero reference would require division by zero.
> >
> > Use an absolute tolerance near zero.
>
> **3.** At 2,000 images per minute, how many seconds for 5,000 images? Express 16,777,216 bytes in MiB.
>
> > [!success]- Show solution 3
> > $5000/2000=2.5$ minutes.
> >
> > Multiply by 60 seconds per minute to get 150 seconds.
> >
> > Divide by $1,048,576$ bytes per MiB to get 16 MiB.

## 5 · Algebra as the language of equal quantities

Suppose a ticket office charges a fixed fee of 3 plus 5 per ticket. You can calculate the price of six tickets. You can also start from the total and recover how many tickets were bought. Algebra gives both questions the same language.

### What a letter can do

Let $x$ stand for the ticket count. Multiplication is often written by putting symbols next to each other. So $5x$ means $5\times x$. The number 5 is the **coefficient**, and the fixed 3 is a **constant**.

$$
5x+3
$$

This is an **expression**. It describes an amount. Equating it to 33 produces an **equation**, a claim that may hold for some values of the variable.

$$
5x+3=33
$$

When $x=6$ the left side becomes $5(6)+3=33$. This replacement is called substitution. It is also the simplest way to check a proposed solution.

### Why like terms combine

Three groups of $x$ and two more groups of $x$ make five groups of $x$. A fixed 7 remains separate because its value does not depend on $x$.

$$
3x+7+2x=(3+2)x+7=5x+7
$$

The terms $x$ and $x^2$ cannot be merged this way. For instance, $x+x^2$ equals 2 at $x=1$ and 6 at $x=2$. Doubling the input has tripled the result, which no fixed multiple of $x$ would do.

Two copies of a whole group must include two copies of **every** term inside it. This is the distributive law.

$$
2(x+3)=(x+3)+(x+3)=2x+6
$$

Multiplying two groups follows the same idea. In particular, squaring a difference produces two matching middle terms.

$$
(x-3)^2=x(x-3)-3(x-3)=x^2-6x+9
$$

Reading the distributive law backward is factoring. A minus sign outside parentheses multiplies the entire group by $-1$, so $-(x-4)=-x+4$.

### Worked example · Solving when the unknown occurs on both sides

Find the number that makes both sides equal.

$$
3(x+2)-4=2x+11
$$

**Step 1.** Expand only the grouped product. Leave the right side unchanged.

$$
3x+6-4=2x+11
$$

**Step 2.** Combine the two fixed amounts.

$$
3x+2=2x+11
$$

**Step 3.** Subtract $2x$ from both sides. Equal quantities stay equal after subtracting the same amount.

$$
3x+2-2x=2x+11-2x
$$

$$
x+2=11
$$

**Step 4.** Undo the remaining addition.

$$
x+2-2=11-2
$$

$$
\boxed{x=9}
$$

**Check your reasoning.** Check the original equation. The left side is $3(9+2)-4=29$ and the right side is $2(9)+11=29$. Both sides agree.

### When the letter disappears

Sometimes the same variable term cancels from both sides. If the line left behind is true, such as $4=4$, every allowed value works. If it is false, such as $4=7$, there is no solution. Neither result tells you that the missing letter equals zero.

> [!question]- Practice · 3 problems to try on your own
>
> **1.** Simplify $2a+3b-a+4b$. Verify at $a=2,b=1$.
>
> > [!success]- Show solution 1
> > Collect the coefficients to get $(2-1)a+(3+4)b=a+7b$.
> >
> > Substitution gives 9.
> >
> > Directly, $4+3-2+4=9$.
>
> **2.** Expand $(x-3)^2$ and factor $6x+9$.
>
> > [!success]- Show solution 2
> > Multiplying term by term gives $x^2-3x-3x+9=x^2-6x+9$.
> >
> > The common factor 3 gives $3(2x+3)$.
>
> **3.** Solve $4(x-2)=2x+6$. What happens to $x$ in $2x+1=2x+3$?
>
> > [!success]- Show solution 3
> > Expand to $4x-8=2x+6$.
> >
> > Subtract $2x$, add 8, then divide by 2 to get $x=7$.
> >
> > The second equation reduces to $1=3$, so no value works.

## 6 · Formulas, bounds and simultaneous equations

A formula can describe many cases. Solving for a particular letter is a way of changing which quantity you want the formula to tell you. The other letters stand for known numbers during that calculation.

### Changing the subject of a formula

Take the area of a triangle. If you know its area $A$ and base $b$, you can recover its height $h$.

$$
A=\frac{bh}{2}
$$

Multiply both sides by two to undo division. Then divide by the nonzero base.

$$
2A=bh\qquad\Longrightarrow\qquad h=\frac{2A}{b}
$$

The units agree. Area divided by a length is a length.

### Why inequalities reverse

An inequality describes a range. Adding the same number preserves order.

Multiplying or dividing by a negative reverses order because it reflects the number line.

Start with $2<5$. On multiplying by $-1$ the numbers become $-2$ and $-5$. Now $-2$ is farther right, so $-2>-5$. The same reversal matters when undoing a negative coefficient.

$$
-3x\le12\qquad\Longrightarrow\qquad x\ge-4
$$

Check a point such as zero. The original comparison becomes $0\le12$, which is true.

### When two measurements share two unknowns

One equation with two unknowns usually allows many pairs. A second independent equation can distinguish them. **Elimination** combines equations so a quantity they share cancels. **Substitution** expresses one quantity in terms of the other and replaces it.

### Worked example · Separate a fixed cost from a variable cost

A trip of 2 km costs 11 units. A trip of 5 km costs 23 units. Both have the same starting fee and the same price per kilometer. Find both prices.

**Step 1.** Let $a$ be the starting fee and $b$ the per-kilometer price.

$$
\begin{aligned}a+2b&=11\\a+5b&=23\end{aligned}
$$

**Step 2.** Subtract the shorter trip from the longer trip. The extra cost comes only from the three extra kilometers.

$$
(a+5b)-(a+2b)=23-11
$$

$$
3b=12\quad\Longrightarrow\quad b=4
$$

**Step 3.** Substitute into the shorter trip.

$$
a+2(4)=11\quad\Longrightarrow\quad a=3
$$

**Check your reasoning.** The starting fee is 3 and each kilometer costs 4. For the longer trip, $3+5(4)=23$. This checks both observations.

> [!question]- Practice · 3 problems to try on your own
>
> **1.** Rearrange $y=wx+b$ for $w$. Find $w$ for $x=3,y=11,b=2$. What if $x=0$?
>
> > [!success]- Show solution 1
> > Subtract $b$ and divide by $x$ to obtain $w=(y-b)/x=9/3=3$.
> >
> > At $x=0$, $y=b$ leaves every weight possible, while $y\ne b$ leaves none.
>
> **2.** A container weighs 3 kg. Each parcel adds 1.5 kg. Under a 14 kg limit, how many whole parcels fit?
>
> > [!success]- Show solution 2
> > $3+1.5B\le14$ gives $B\le11/1.5\approx7.33$.
> >
> > Seven parcels give a total of 13.5 kg.
> >
> > Eight give 15 kg and exceeds the budget.
>
> **3.** Solve $x+y=8$ and $x-y=2$. Would $2x+2y=16$ supply independent information if used instead of the second equation?
>
> > [!success]- Show solution 3
> > Add the equations to obtain $2x=10$, hence $x=5$ and $y=3$.
> >
> > Doubling the first equation repeats it, leaving many possible pairs.

## 7 · Polynomials and quadratic equations

A rectangular garden is two meters longer than it is wide. If the width is $x$, the area is $x(x+2)$. A product of two changing lengths brings a square into the calculation.

$$
x(x+2)=x^2+2x
$$

A polynomial adds terms whose variable powers are nonnegative integers. Its degree is the highest power with a nonzero coefficient.

Comparing high powers helps predict how computation changes with input size.

### Why factoring helps

When multiplying two groups, every term in the first group must meet every term in the second. A small table makes the middle terms visible.

| Multiply | $x$ | $3$ |
|---|---:|---:|
| $x$ | $x^2$ | $3x$ |
| $2$ | $2x$ | $6$ |

Adding the cells gives $(x+2)(x+3)=x^2+5x+6$. To run this backward, find two numbers whose sum is 5 and product is 6.

If a product equals zero, at least one factor must be zero. This lets you turn one quadratic equation into two simple linear equations.

### Worked example · Finding lengths from an area

The garden has area 35 square meters. Find its dimensions.

**Step 1.** Set the product of the two lengths equal to the area. Move everything to one side.

$$
x(x+2)=35\quad\Longrightarrow\quad x^2+2x-35=0
$$

**Step 2.** Find two numbers with product $-35$ and sum 2. They are 7 and $-5$.

$$
(x+7)(x-5)=0
$$

**Step 3.** Set each factor to zero separately.

$$
x+7=0\quad\text{or}\quad x-5=0
$$

$$
x=-7\quad\text{or}\quad x=5
$$

**Check your reasoning.** The equation has two real roots. A physical length must be positive. The width is 5 m and the length is 7 m. Their product is $35\,\mathrm{m}^2$.

### Completing a square when factoring is difficult

Expanding $(x+r)^2$ gives $x^2+2rx+r^2$. The middle coefficient is twice $r$. This tells us which number to add when the square is incomplete.

$$
x^2+6x=2
$$

Half of 6 is 3. Add $3^2$ to both sides.

$$
x^2+6x+9=2+9\quad\Longrightarrow\quad(x+3)^2=11
$$

Both signs can square to 11.

$$
x+3=\pm\sqrt{11}\quad\Longrightarrow\quad x=-3\pm\sqrt{11}
$$

The same method produces a rule for every quadratic. Begin with $ax^2+bx+c=0$ and $a\ne0$. Multiplying by $4a$ and adding the missing square gives

$$
4a^2x^2+4abx=-4ac
$$

$$
(2ax+b)^2=b^2-4ac
$$

Take both square roots, subtract $b$ and divide by $2a$.

$$
\boxed{x=\frac{-b\pm\sqrt{b^2-4ac}}{2a}}
$$

The expression under the root is the **discriminant**. A positive value gives two real roots, zero a repeated real root and a negative value no real roots.

### Rational expressions and missing values

A ratio of polynomials is a rational expression. Only common factors may cancel. Keep every original denominator restriction even after simplification.

$$
\frac{x^2-1}{x-1}=\frac{(x-1)(x+1)}{x-1}=x+1\quad(x\ne1)
$$

The original denominator is still zero at 1. Keep that restriction even after cancellation. It will help explain limits later.

> [!question]- Practice · 3 problems to try on your own
>
> **1.** Evaluate $x^3-2x+4$ at $x=-2$. What degree remains in $(x^2+3x)-(x^2-x)$?
>
> > [!success]- Show solution 1
> > $(-2)^3-2(-2)+4=-8+4+4=0$.
> >
> > The squares cancel and $3x+x=4x$, which has degree one.
>
> **2.** Factor $x^2-16$ and solve $x^2=5x$. Why might dividing by $x$ lose a solution?
>
> > [!success]- Show solution 2
> > $x^2-16=(x-4)(x+4)$.
> >
> > The second equation gives $x(x-5)=0$, with roots 0 and 5.
> >
> > Dividing by $x$ silently excludes zero.
>
> **3.** Solve $x^2-6x+9=0$. How many real roots does $x^2+1=0$ have?
>
> > [!success]- Show solution 3
> > The first expression is $(x-3)^2$, giving a repeated root at 3.
> >
> > In the second, a real square cannot equal $-1$.
> >
> > We revisit this in the chapter on complex numbers.

## 8 · Exponential change and logarithms

Adding three each round and multiplying by three each round look similar only at the start. Write the first few values and the difference becomes clear.

| Round | 0 | 1 | 2 | 3 | 4 |
|---|---:|---:|---:|---:|---:|
| Start at 2, add 3 | 2 | 5 | 8 | 11 | 14 |
| Start at 2, multiply by 3 | 2 | 6 | 18 | 54 | 162 |

In exponential growth or decay, each step multiplies by a constant factor. If a value starts at $A$ and the factor is $r$, after $n$ steps it is $Ar^n$.

When both sides are powers of the same positive base other than one, equate the exponents.

### What a logarithm asks

When the unknown is the exponent, taking a logarithm names that missing number. These two statements express exactly the same fact.

$$
2^3=8\quad\Longleftrightarrow\quad\log_2 8=3
$$

The little 2 is the **base**. Read the expression as “log base two of eight.” In real arithmetic the base must be positive and different from one. The quantity inside the logarithm must be positive.

### Why multiplication becomes addition

Let $u=b^m$ and $v=b^n$. Their product is $b^{m+n}$. Asking for its exponent therefore gives $m+n$. Similar reasoning gives the quotient and power rules.

$$
\begin{aligned}\log_b(uv)&=\log_b u+\log_b v\\\log_b(u/v)&=\log_b u-\log_b v\\\log_b(u^r)&=r\log_b u\end{aligned}
$$

For example, $\log_2(4+4)=3$, while $\log_2 4+\log_2 4=4$. Addition inside the logarithm does not split this way.

The natural logarithm $\ln$ uses the base $e\approx2.71828$. We will see in calculus why this base is convenient. A calculator with a natural log key can handle any valid base by taking the ratio $\ln u/\ln b$.

### Worked example · How long does repeated growth take?

A quantity starts at 50 and grows by 20% per round. At which whole round will it first reach at least 100?

**Step 1.** Convert the percentage to a multiplier. The new value is the original 100% plus 20%, giving a factor of 1.2.

$$
50(1.2)^n\ge100
$$

**Step 2.** Divide by 50. Apply the increasing natural logarithm to both sides.

$$
(1.2)^n\ge2\quad\Longrightarrow\quad n\ln(1.2)\ge\ln2
$$

**Step 3.** Divide by the positive number $\ln(1.2)$.

$$
n\ge\frac{\ln2}{\ln1.2}\approx3.802
$$

**Check your reasoning.** After three rounds the value is 86.4. After four it is 103.68. The first whole round meeting the target is four. For a decay factor between zero and one its logarithm is negative, so remember the inequality reversal.

> [!question]- Practice · 3 problems to try on your own
>
> **1.** Solve $4^x=32$. What fraction remains after two successive reductions of 20%?
>
> > [!success]- Show solution 1
> > Write $4^x=2^{2x}$ and $32=2^5$.
> >
> > Then $x=5/2$.
> >
> > Each reduction leaves a factor 0.8, so $0.8^2=0.64$, or 64%.
>
> **2.** Find $\log_2(1/16)$. Solve $3^x=7$ using a calculator.
>
> > [!success]- Show solution 2
> > $1/16=2^{-4}$ gives $-4$.
> >
> > Take natural logs, $x\ln3=\ln7$.
> >
> > Divide by $\ln3$ to get $x\approx1.7712$.
>
> **3.** How many doublings take 5 to 160? Why can't a log plot include exact zero?
>
> > [!success]- Show solution 3
> > $160/5=32=2^5$, so five doublings.
> >
> > A positive base raised to any finite real power stays positive.
> >
> > Zero has no finite real logarithm.

## 9 · Sequences, sums and recurring patterns

A list with a rule is a **sequence**. Adding its terms produces a **series**. Subscripts label positions. If a sequence starts at $a_0$, then $a_3$ follows three changes from the initial value.

### Two ways to describe the same pattern

Start at 5 and add 2 each time. The recursive form tells you how to move from one term to the next. The direct form lets you jump to a chosen position.

$$
a_0=5,\quad a_{n+1}=a_n+2\qquad a_n=5+2n
$$

For a geometric sequence, replace the fixed addition by multiplication by a constant $r$. Starting at $a$, the term at index $n$ is $ar^n$.

### Reading a sum aloud

Read $\sum_{i=1}^{n}x_i$ as “sum x sub i from i equals one through n.” The subscript names an entry. The symbol $\prod$ uses multiplication instead.

Take $x_1=2,x_2=3,x_3=5$. The expression following the large symbol tells you exactly what gets repeated.

$$
\sum_{i=1}^{3}x_i^2=2^2+3^2+5^2=38
$$

$$
\left(\sum_{i=1}^{3}x_i\right)^2=(2+3+5)^2=100
$$

### Worked example · Why a geometric sum has a shortcut

Find the total of the first five terms starting at 1 and multiplying by 3 each time.

**Step 1.** Write the sum as powers, then multiply the entire sum by the ratio.

$$
\begin{aligned}S&=1+3+3^2+3^3+3^4\\3S&=3+3^2+3^3+3^4+3^5\end{aligned}
$$

**Step 2.** Subtract the original sum. Every shared power cancels.

$$
3S-S=3^5-1\quad\Longrightarrow\quad2S=242
$$

**Step 3.** Divide and check by direct addition.

$$
S=121=1+3+9+27+81
$$

**Check your reasoning.** The cancellation works for any first term $a$ and $n$ terms. It leaves $(1-r)S=a(1-r^n)$. When $r=1$ every term equals $a$ and the sum is $na$.

### When infinitely many terms have a finite total

If $|r|<1$, repeated multiplication drives $r^n$ toward zero. In the finite sum formula the remaining tail shrinks. The total approaches

$$
\lim_{n\to\infty}\frac{a(1-r^n)}{1-r}=\frac{a}{1-r}
$$

The symbol on the left asks where the totals head as more terms are included. A limit describes that destination, even if no particular partial sum reaches it.

> [!question]- Practice · 3 problems to try on your own
>
> **1.** Add $1+1/2+1/4+1/8$. What does the sum approach if you keep going?
>
> > [!success]- Show solution 1
> > The first four terms give $(1-1/16)/(1-1/2)=15/8=1.875$.
> >
> > The infinite sum approaches $1/(1-1/2)=2$.
>
> **2.** Use $x_1=2,x_2=3,x_3=5$. Compute $\prod_{i=1}^3 x_i$ and $(1/3)\sum_{i=1}^3(x_i-3)^2$ for the same entries.
>
> > [!success]- Show solution 2
> > The product is $2\times3\times5=30$.
> >
> > Deviations from 3 are $-1,0,2$.
> >
> > Their squares sum to 5, so the requested average is $5/3$.
>
> **3.** Starting with 2, use $a_{n+1}=2a_n+1$ three times. Does $a_n=3\cdot2^n-1$ fit?
>
> > [!success]- Show solution 3
> > The values are 5, 11 and 23.
> >
> > The expression gives 2 at zero and substitution gives $2(3\cdot2^n-1)+1=3\cdot2^{n+1}-1$, verifying all steps.

# Part II · Functions, geometry and waves

## 10 · From a rule to a graph

An equation can be used in two directions. In $y=2x+1$ we could ask which $x$ gives a chosen $y$. We could also let $x$ vary and watch how the answer changes. This second viewpoint is the beginning of a function.

### What the parentheses mean

A function assigns exactly one output to each allowed input. $f(x)$ means “f evaluated at x.” Two different inputs may share an output.

Name a rule once and you can reuse it throughout a calculation.

Writing $f(3)$ asks you to replace every occurrence of the input in the rule by 3. When the input is negative, parentheses keep its sign attached.

$$
f(x)=2x+1\qquad f(-3)=2(-3)+1=-5
$$

### What can go in and what can come out?

The domain is the set of allowed inputs. The range consists of the outputs actually reached.

A codomain is a declared set of possible outputs that can be larger than the range. Square brackets include endpoints and round brackets exclude them.

For $\sqrt{x-2}$ the quantity inside the root must be nonnegative, so $x\ge2$. At 2 the result is zero. Larger inputs give every positive result. The domain is $[2,\infty)$ and range $[0,\infty)$. Infinity marks an unbounded direction.

### Turning a rule into a picture

An ordered pair $(x,y)$ gives the horizontal coordinate first, then the vertical. The axes cross at the origin $(0,0)$. Conventional graphs increase upward.

Image arrays often start at the top left, with row indices increasing downward.

Every column below gives a point. For instance, when the input is 1 the output is 3. Plot the point $(1,3)$ by moving one step right and three up.

| $x$ | −2 | −1 | 0 | 1 | 2 |
|---|---:|---:|---:|---:|---:|
| $2x+1$ | −3 | −1 | 1 | 3 | 5 |
| $x^2$ | 4 | 1 | 0 | 1 | 4 |

The first row of outputs increases by two at every step. The second changes by different amounts. This is why the first graph is straight and the second bends.

A straight line has form $y=mx+b$. The multiplier $m$ sets its slope and $b$ its vertical intercept. Strictly, a linear map sends zero to zero.

Adding a nonzero bias makes the rule affine. Many ML libraries call both linear layers.

For two distinct horizontal positions the slope is $m=(y_2-y_1)/(x_2-x_1)$. Use the same subtraction order twice.

Substitute either point into $b=y-mx$ to find the intercept.

### Worked example · Recovering a rule from two points

A straight line passes through $(2,9)$ and $(5,15)$. Find the equation and its height at $x=4$.

**Step 1.** Find the changes using the same subtraction order.

$$
\Delta y=15-9=6\qquad\Delta x=5-2=3
$$

**Step 2.** Divide the vertical change by the horizontal change.

$$
m=\frac{\Delta y}{\Delta x}=\frac63=2
$$

**Step 3.** Substitute one known point into $y=2x+b$ and undo the multiplication term by subtracting it.

$$
9=2(2)+b\quad\Longrightarrow\quad b=5
$$

**Step 4.** Evaluate the recovered rule.

$$
y=2x+5\qquad y(4)=2(4)+5=13
$$

**Check your reasoning.** The other point satisfies $2(5)+5=15$. The estimate 13 is between the two observed heights. If straightness were only an assumption, predicting beyond the observed interval would need evidence.

Read the axes, units, scale and sample locations before interpreting a curve. A line between observations may be an interpolation.

Extending a pattern beyond the measured range is extrapolation.

> [!question]- Practice · 3 problems to try on your own
>
> **1.** For $g(x)=x^2$, compare $g(-3)$ and $g(3)$. Is this still a function?
>
> > [!success]- Show solution 1
> > Both outputs are 9.
> >
> > Each input determines exactly one value, so yes.
> >
> > Recovering the original sign from 9 alone is impossible.
>
> **2.** Find the domain of $1/(x-4)$ and of $\ln(x+2)$.
>
> > [!success]- Show solution 2
> > Exclude 4 from the first domain because of division by zero.
> >
> > Require $x+2>0$ for the second, giving $x>-2$.
>
> **3.** Find the line through $(1,7)$ and $(3,3)$. What if both horizontal coordinates were the same but the heights differed?
>
> > [!success]- Show solution 3
> > $m=(3-7)/(3-1)=-2$, and $b=7-(-2)=9$.
> >
> > The line is $y=-2x+9$.
> >
> > A vertical line has undefined slope and cannot assign one height per horizontal input.

## 11 · Changing, combining and reversing functions

A complicated rule often becomes understandable when you separate its stages. In $(2x+1)^2$, the input is first doubled, then increased by one, then squared. Each stage changes what the next stage sees.

### Recognize the shape

The graph of $y=x^2$ is a parabola. Moving it horizontally and vertically gives $a(x-h)^2+k$. Its turning point is $(h,k)$ since the square becomes zero at $x=h$.

For $a>0$ this is a minimum.

An exponential $f(x)=a b^x$ with $a>0$ grows for $b>1$ and decays for $0<b<1$. Equal input steps multiply the output by equal factors.

A line adds equal amounts instead.

The log reverses exponential growth. Multiplying the input by a fixed factor adds a constant to the log. For $x>0$, $\log_b x=\ln x/\ln b$.

This follows by taking natural logs of $b^y=x$.

A piecewise function changes rule depending on the input. One useful example keeps positive values and clips negative ones to zero. Its name in mathematics here is $h$.

$$
h(x)=\max(0,x)=\begin{cases}0&x\le0\\x&x>0\end{cases}
$$

To read the brace, choose the line whose condition is true. For example, $h(-4)=0$ uses the upper line, while $h(3)=3$ uses the lower one.

A graph can join continuously at the boundary while still having a corner.

### Order and reversibility

Composition sends one function's output into another. In $(g\circ f)(x)=g(f(x))$ work from inside out. The output of $f$ must fit the input expected by $g$.

An inverse undoes a function on its range. To recover a unique input, distinct inputs must give distinct outputs. $f^{-1}(x)$ means the inverse function here.

$1/f(x)$ is the reciprocal.

Take $f(x)=2x+1$. Undo the addition first, then the doubling. This gives $f^{-1}(y)=(y-1)/2$. The order of the inverse steps reverses the order of the original operations.

For $g(x)=a f(x-h)+k$, the old input zero is reached when $x=h$.

Thus $h$ shifts the graph horizontally, $a$ scales its height and $k$ shifts it vertically. A negative $a$ reflects it vertically too.

### Worked example · When can you undo a square?

Given $g(x)=(x-3)^2+2$, recover the input from an output of 11.

**Step 1.** Undo the final addition.

$$
11=(x-3)^2+2\quad\Longrightarrow\quad9=(x-3)^2
$$

**Step 2.** Allow both signs when undoing the square.

$$
x-3=3\quad\text{or}\quad x-3=-3
$$

**Step 3.** Add 3 to both possibilities.

$$
x=6\quad\text{or}\quad x=0
$$

**Check your reasoning.** Both answers work. The input values are equally far from 3. Restricting the original domain to $x\ge3$ selects the right-hand branch and makes the inverse $3+\sqrt{y-2}$ for $y\ge2$.

### What a formula leaves out

A model makes assumptions explicit. Choose a measurable output, inputs with units and a rule. Compare predictions with observations.

A residual is often defined as observed minus predicted. State your sign convention.

For example, a line may fit the first two measurements of a journey. A later change in speed can break the rule. Always separate what was measured from what the function assumes between measurements.

> [!question]- Practice · 3 problems to try on your own
>
> **1.** Find the minimum of $2(x+1)^2+5$. What happens if the leading 2 becomes $-2$?
>
> > [!success]- Show solution 1
> > At $x=-1$ the square vanishes, leaving 5.
> >
> > With the negative multiplier this becomes a maximum and the function has no lower bound.
>
> **2.** Let $f(x)=2x+1$. For $h(x)=\max(0,x)$, compute $h(f(-2))$ and $f(h(-2))$.
>
> > [!success]- Show solution 2
> > $f(-2)=-3$ so the first output is 0.
> >
> > In the second, $h(-2)=0$, then $f(0)=1$.
>
> **3.** Where does the point $(2,5)$ on $f$ move on $g(x)=3f(x+4)-1$?
>
> > [!success]- Show solution 3
> > Solve $x+4=2$ for $x=-2$.
> >
> > The new height is $3(5)-1=14$.
> >
> > The point moves to $(-2,14)$.

## 12 · Length, area and similarity

Counting equal squares gives an intuitive route from arithmetic to geometry. Five rows of eight square tiles cover forty square units. A triangle with the same base and height occupies half that area because a second copy completes a parallelogram.

A point is a location. A segment joins two endpoints. Length uses ordinary units, area uses square units and volume uses cubic units.

A rectangular region of width $w$ and height $h$ contains $wh$ unit squares.

$$
A_{\text{rectangle}}=wh\qquad A_{\text{triangle}}=\frac{bh}{2}
$$

### Finding the diagonal

In a right triangle the two shorter sides $a,b$ meet at a right angle. The opposite side $c$ is the hypotenuse.

Arrange four identical copies inside a square of side $a+b$, leaving a central square whose sides each have length $c$.

The outer square has area $(a+b)^2$. Each triangle has area $ab/2$. Subtract the triangles to find the area of the square left in the middle.

$$
c^2=(a+b)^2-4\left(\frac{ab}{2}\right)
$$

$$
c^2=a^2+2ab+b^2-2ab=a^2+b^2
$$

Measure displacement by subtracting corresponding coordinates.

The straight-line distance is the square root of the sum of squared differences.

A grid path restricted to horizontal and vertical moves uses the sum of absolute differences, called Manhattan distance.

### Worked example · Straight across or along the edges?

Find the straight and grid distances between $(1,2)$ and $(4,6)$.

**Step 1.** Find the horizontal and vertical displacements. They make a right angle.

$$
\Delta x=4-1=3\qquad\Delta y=6-2=4
$$

**Step 2.** Use the diagonal for the shortest straight path.

$$
d=\sqrt{3^2+4^2}=\sqrt{9+16}=5
$$

**Step 3.** For a grid path add the two distances traveled along the axes.

$$
d_{\text{grid}}=|3|+|4|=7
$$

**Check your reasoning.** Five is shorter than seven, as expected. Reversing the journey changes both displacement signs but leaves both distances unchanged.

### Changing scale

A triangle has interior angles summing to $180^\circ$ in the ordinary plane. Equal corresponding angles give similar triangles.

Their corresponding lengths differ by one common scale factor.

A factor of $k$ in each length makes areas grow by $k^2$ and volumes by $k^3$. In three dimensions, first find the horizontal diagonal, then use it as one side of a second right triangle.

$$
d=\sqrt{(\Delta x)^2+(\Delta y)^2+(\Delta z)^2}
$$

> [!question]- Practice · 3 problems to try on your own
>
> **1.** Find both distances from $(2,3)$ to $(-1,3)$.
>
> > [!success]- Show solution 1
> > The differences are $-3$ and 0.
> >
> > Straight distance is $\sqrt9=3$ and grid distance is $3+0=3$.
> >
> > Moving along a single axis makes them equal.
>
> **2.** A right triangle has hypotenuse 13 and leg 5. Find the other leg.
>
> > [!success]- Show solution 2
> > $b^2=13^2-5^2=169-25=144$.
> >
> > A length is nonnegative, so $b=12$.
>
> **3.** A triangle with base 6 and height 4 is enlarged by factor 3. What is its new area?
>
> > [!success]- Show solution 3
> > Original area is $6(4)/2=12$.
> >
> > New dimensions are 18 and 12, giving area 108.
> >
> > Length triples and area grows by $3^2=9$.

## 13 · Angles, the unit circle and rotations

A rotation keeps the distance to the center fixed. Put a point one unit from the origin and rotate it. Its horizontal and vertical positions are two numbers that tell us where the rotation ended. Those numbers are cosine and sine.

### Two ways of measuring a turn

One full turn is 360 degrees. A radian measures arc length divided by radius. Circumference is $2\pi r$, so a turn contains $2\pi$ radians.

Multiply degrees by $\pi/180$ to convert them.

A circle of radius $r$ has circumference $2\pi r$, where $\pi$ is the ratio of circumference to diameter. For a rotation measured in radians, arc length is $r\theta$. A full turn therefore measures $2\pi$ radians.

From an acute angle $\theta$ in a right triangle, label the sides opposite, adjacent and hypotenuse.

Define sine as opposite over hypotenuse, cosine as adjacent over hypotenuse and tangent as opposite over adjacent.

Similar triangles explain why these ratios depend only on the angle.

$$
\sin\theta=\frac{\text{opposite}}{\text{hypotenuse}}\qquad\cos\theta=\frac{\text{adjacent}}{\text{hypotenuse}}
$$

Center a circle of radius one at the origin.

Starting from the positive horizontal axis, move counterclockwise by angle $\theta$. The endpoint is $(\cos\theta,\sin\theta)$.

This extends the triangle ratios to negative angles and complete turns.

| Angle | 0 | $\pi/2$ | $\pi$ | $3\pi/2$ | $2\pi$ |
|---|---:|---:|---:|---:|---:|
| Horizontal coordinate | 1 | 0 | −1 | 0 | 1 |
| Vertical coordinate | 0 | 1 | 0 | −1 | 0 |

An identity holds throughout its domain. The circle equation $x^2+y^2=1$ gives $\cos^2\theta+\sin^2\theta=1$.

Reflecting across the horizontal axis leaves cosine unchanged and reverses sine.

A useful special angle comes from halving an equilateral triangle of side 2. The half-triangle has hypotenuse 2 and short leg 1. The remaining leg is $\sqrt{4-1}=\sqrt3$. The angle opposite the short leg is $30^\circ$, so its sine is $1/2$ and cosine is $\sqrt3/2$.

### Worked example · Rotating around a point away from the origin

Rotate $(4,2)$ a quarter turn counterclockwise around $(1,1)$.

**Step 1.** Move the center to the origin by subtracting its coordinates.

$$
(4-1,2-1)=(3,1)
$$

**Step 2.** A quarter turn sends the rightward direction up and the upward direction left. The rule is $(x,y)\mapsto(-y,x)$.

$$
(3,1)\mapsto(-1,3)
$$

**Step 3.** Put the original center back.

$$
(-1+1,3+1)=\boxed{(0,4)}
$$

**Check your reasoning.** The distance from the center before and after is $\sqrt{10}$. A rotation has preserved length.

### Turning through any angle

Translation adds a displacement. Scaling multiplies coordinates.

For counterclockwise rotation, the original horizontal unit step becomes $(\cos\theta,\sin\theta)$ and the vertical step becomes $(-\sin\theta,\cos\theta)$.

Combine $x$ copies of the first with $y$ copies of the second.

$$
\begin{aligned}x'&=x\cos\theta-y\sin\theta\\y'&=x\sin\theta+y\cos\theta\end{aligned}
$$

Putting in the quarter-turn values, cosine zero and sine one, recovers the short rule above.

> [!question]- Practice · 3 problems to try on your own
>
> **1.** Convert $30^\circ$ to radians and $3\pi/2$ to degrees.
>
> > [!success]- Show solution 1
> > $30\pi/180=\pi/6$.
> >
> > Multiply the second quantity by $180/\pi$ to get $270^\circ$.
>
> **2.** A ray of length 10 rises at $30^\circ$. Given $\sin30^\circ=1/2$ and $\cos30^\circ=\sqrt3/2$, find its horizontal and vertical changes.
>
> > [!success]- Show solution 2
> > Horizontal change is $10\cos30^\circ=5\sqrt3\approx8.66$.
> >
> > Vertical change is $10\sin30^\circ=5$.
>
> **3.** When $\theta$ is between $\pi$ and $3\pi/2$ and $\sin\theta=-3/5$, find cosine.
>
> > [!success]- Show solution 3
> > Its magnitude is $\sqrt{1-9/25}=4/5$.
> >
> > That part of the circle has negative horizontal coordinates, so $\cos\theta=-4/5$.

## 14 · How a circle becomes a wave

Picture a point traveling around a circle at a steady speed. Record just its vertical position as time passes. It rises, turns, falls through zero, reaches a low point and returns. One trip around the circle creates one cycle of a sine wave.

### Reading the parts of a wave

A positive period $T$ satisfies $f(t+T)=f(t)$ for every $t$. The smallest positive period, when it exists, is the fundamental period.

Frequency in hertz counts cycles per second and equals $1/T$ for a period measured in seconds.

A useful signal is $y(t)=A\sin(2\pi ft+\phi)+c$.

Amplitude $A\ge0$ measures deviation from the center, $f$ sets frequency, phase $\phi$ sets where the cycle starts and $c$ shifts the center.

The angle $2\pi ft$ multiplies turns per second by seconds, then converts turns to radians. At one quarter of a cycle, a sine starting from zero has reached its top.

| Fraction of one cycle | Start | Quarter | Half | Three quarters | Full |
|---|---:|---:|---:|---:|---:|
| Angle | 0 | $\pi/2$ | $\pi$ | $3\pi/2$ | $2\pi$ |
| $\sin\theta$ | 0 | 1 | 0 | −1 | 0 |
| $2\sin\theta+1$ | 1 | 3 | 1 | −1 | 1 |

### Worked example · Unpacking a wave equation

Find the frequency, period, range and starting height. Time is measured in seconds.

$$
y(t)=2\sin(10\pi t+\pi/2)+1
$$

**Step 1.** Compare the coefficient of time with $2\pi f$.

$$
2\pi f=10\pi\quad\Longrightarrow\quad f=5\ \mathrm{Hz}
$$

**Step 2.** Invert the frequency to find the length of a cycle.

$$
T=1/5=0.2\ \text{seconds}
$$

**Step 3.** The center is 1 and the amplitude is 2. For the initial value set time to zero.

$$
1-2\le y\le1+2\qquad y(0)=2\sin(\pi/2)+1=3
$$

**Check your reasoning.** The wave starts at its highest point. After half a period, 0.1 seconds, it reaches its lowest point, $-1$.

> [!question]- Practice · 3 problems to try on your own
>
> **1.** What is the period of a 50 Hz wave in milliseconds? How many cycles occur in 0.3 seconds?
>
> > [!success]- Show solution 1
> > $1/50=0.02$ seconds, or 20 ms.
> >
> > The wave makes $50(0.3)=15$ cycles.
>
> **2.** For $3\sin(4\pi t)-2$ find frequency, range and initial value.
>
> > [!success]- Show solution 2
> > Match $4\pi=2\pi f$ to get 2 Hz.
> >
> > The range is $-2\pm3$, or $[-5,1]$.
> >
> > Sine starts at zero, so the initial value is $-2$.
>
> **3.** A wave has its first peak at 0.05 seconds and its next peak at 0.25 seconds. Its maximum is 8 and its minimum is 2. Find the frequency, center and amplitude.
>
> > [!success]- Show solution 3
> > The time between adjacent peaks is $0.25-0.05=0.20$ seconds.
> >
> > The frequency is $1/0.20=5$ Hz.
> >
> > The midpoint is $(8+2)/2=5$. The distance up to the peak is $8-5=3$, the amplitude.

# Part III · Linear algebra

## 15 · Vectors, scaling and direction

A temperature can be described by one number, a **scalar**. Wind needs more information. Even if you know its speed, you still need its direction. A pair giving eastward and northward movement describes both at once.

### Building a vector

A vector is an ordered list of components. It can represent a displacement or a collection of features. $\mathbb R^3$ means all real three-component vectors.

Coordinate order and units must agree between examples.

Combine corresponding coordinates of equally shaped vectors. The difference $b-a$ is the displacement from $a$ to $b$.

Addition of compatible features also appears inside residual connections.

Scale every coordinate by the same number. A negative scalar reverses direction.

A weighted average uses nonnegative coefficients summing to one, so it lies between the inputs for two vectors.

$$
x=[3,4]\qquad 2x=[6,8]\qquad -x=[-3,-4]
$$

The same pair can represent a point or a step. Adding a step to a point moves it. Subtracting the starting point from the endpoint recovers the step.

### Separating size from direction

The Euclidean norm $\|v\|_2=\sqrt{\sum_i v_i^2}$ generalizes distance.

Divide a nonzero vector by its norm to get a unit vector with the same direction. The one-norm $\|v\|_1=\sum_i|v_i|$ measures a different size.

For $[3,4]$ the length is 5. Dividing both coordinates by 5 changes the length to one while preserving their ratio. This is useful when two measurements have different strengths but you want to compare patterns.

### How much do two directions agree?

Multiply corresponding components and sum. $x\cdot w=\sum_i x_iw_i$ returns a scalar. Positive and negative products can cancel.

For nonzero vectors a zero dot product means perpendicular directions.

For nonzero vectors $a,b$, $\cos\theta=(a\cdot b)/(\|a\|_2\|b\|_2)$. Divide out both lengths to compare directions alone.

The result runs from $-1$ to 1 and is not a probability.

The formula follows by finding the squared distance between the endpoints in two ways.

 Expanding coordinates gives $\|a\|^2+\|b\|^2-2a\cdot b$. Dropping a perpendicular from one endpoint gives the projection length $\|b\|\cos\theta$ along $a$. Pythagoras then gives the same expression with $\|a\|\|b\|\cos\theta$ in place of the dot product.

### Worked example · Comparing two recordings by direction

Find the cosine similarity of two feature vectors $u=[3,4]$ and $v=[4,3]$. Does doubling the second vector affect the result?

**Step 1.** Multiply matching entries, then add.

$$
u\cdot v=3(4)+4(3)=24
$$

**Step 2.** Compute both lengths.

$$
\|u\|=\sqrt{9+16}=5\qquad\|v\|=\sqrt{16+9}=5
$$

**Step 3.** Divide out the lengths.

$$
\cos\theta=\frac{24}{5(5)}=0.96
$$

**Check your reasoning.** Doubling $v$ doubles both its dot product and its length. The ratio becomes $48/50=0.96$. Similarity is unchanged. This number measures direction, not a 96% probability.

### Perpendicular directions in three dimensions

For two ordinary three-dimensional vectors the cross product produces a perpendicular vector.

For $a=(a_1,a_2,a_3)$ and $b=(b_1,b_2,b_3)$ use $(a_2b_3-a_3b_2,a_3b_1-a_1b_3,a_1b_2-a_2b_1)$. Its length is the area of their parallelogram.

For edges $(2,0,0)$ and $(0,3,0)$ the product is $(0,0,6)$. It points out of their plane. Its length 6 equals the rectangle's area. Reversing the order reverses the direction.

> [!question]- Practice · 3 problems to try on your own
>
> **1.** Find the midpoint of $[2,6]$ and $[8,0]$. What happens if both weights are 1 instead?
>
> > [!success]- Show solution 1
> > Use 0.5 each to get $[5,3]$.
> >
> > With ones the sum is $[10,6]$, twice the midpoint.
>
> **2.** Normalize $[-5,12]$. What is its one-norm before normalization?
>
> > [!success]- Show solution 2
> > The length is $\sqrt{25+144}=13$, giving $[-5/13,12/13]$.
> >
> > The one-norm is $5+12=17$.
>
> **3.** Find the dot product of $[3,4]$ and $[-4,3]$. What is $v\cdot v$ for $v=[3,4]$?
>
> > [!success]- Show solution 3
> > The first is $-12+12=0$.
> >
> > The second is $9+16=25$, which equals the square of the norm.

## 16 · Matrices as collections of weighted sums

A shop sells two kinds of fruit at three different markets. A row describing how much fruit you buy can be combined with each market's column of prices. The result is three bills. That operation is matrix multiplication.

### Reading the dimensions

A matrix is a rectangular table.

In $A\in\mathbb R^{m\times n}$, read “A is a real matrix with m rows and n columns.” $A_{ij}$ selects row $i$, column $j$.

We count from one in equations unless stated otherwise.

Addition, subtraction and elementwise multiplication operate on corresponding entries. Multiplying a whole matrix by a scalar scales every entry.

In ML, broadcasting may implicitly reuse one row across many examples.

Multiplying matching entries preserves the table's shape. A matrix product instead sums across a shared dimension. For the shopping example, each quantity needs a price for the same kind of fruit.

For $A$ of shape $m\times k$ and $B$ of shape $k\times n$, each output entry is a row dotted with a column. $C_{ij}=\sum_{r=1}^k A_{ir}B_{rj}$.

The shared length disappears, leaving $m\times n$.

The subscript $r$ walks through the matching entries. You can always start by drawing a finger across a row of the first matrix and down a column of the second.

### Worked example · Four bills from two baskets and two markets

Basket one contains two apples and one pear. Basket two contains one apple and three pears. Apples cost 3 and 2 at the two markets. Pears cost 4 and 5. Calculate every bill.

**Step 1.** Put baskets in the rows of $A$. Put markets in the columns of $B$. Both use the order apples, pears.

$$
A=\begin{bmatrix}2&1\\1&3\end{bmatrix}\qquad B=\begin{bmatrix}3&2\\4&5\end{bmatrix}
$$

**Step 2.** Use row one for both first-basket bills.

$$
C_{11}=2(3)+1(4)=10\qquad C_{12}=2(2)+1(5)=9
$$

**Step 3.** Repeat with row two.

$$
C_{21}=1(3)+3(4)=15\qquad C_{22}=1(2)+3(5)=17
$$

**Step 4.** Assemble the results in the original basket and market order.

$$
AB=\begin{bmatrix}10&9\\15&17\end{bmatrix}
$$

**Check your reasoning.** The first basket is cheaper at the second market, while the second basket is cheaper at the first. The units are pieces of fruit times price per piece, giving money.

### Changing the orientation of a table

$A^\top$ exchanges rows and columns. The entry at $(i,j)$ moves to $(j,i)$. Transposing a product reverses the order, $(AB)^\top=B^\top A^\top$.

Each original row-column comparison is read from the other direction.

When two tables $Q$ and $K$ each have five rows of eight measurements, $QK^\top$ compares every row of one with every row of the other. It produces 25 comparisons.

### Undoing a matrix transformation

The square identity matrix $I$ has ones on its diagonal and zeros elsewhere. Multiplication by $I$ preserves a compatible matrix.

A square matrix $A$ is invertible if a matrix $A^{-1}$ undoes it, giving $AA^{-1}=A^{-1}A=I$.

### Area and the determinant

A square matrix's determinant measures signed volume scaling. In two dimensions use $ad-bc$ for rows $[a,b]$ and $[c,d]$. Its magnitude gives area scaling.

A negative sign reverses orientation. Zero means the map collapses at least one direction.

For a coordinate exchange, the unit square becomes a mirror image. Its area stays one but the determinant is $-1$.

> [!question]- Practice · 3 problems to try on your own
>
> **1.** What shape results from $[8,64]$ times $[64,10]$? How many scalar multiplications does the elementary algorithm perform?
>
> > [!success]- Show solution 1
> > There are 8 rows of 10 outputs.
> >
> > Each uses 64 products, giving $8(10)(64)=5120$ multiplications.
> >
> > Reversing the matrices fails because 10 and 8 differ.
>
> **2.** Both $Q$ and $K$ have shape $[5,8]$. Compare with $QK^\top$. What shape is $Q^\top K$? Does it represent the same comparisons?
>
> > [!success]- Show solution 2
> > $[8,5]$ times $[5,8]$ yields $[8,8]$.
> >
> > It pairs feature columns over positions, a different operation.
>
> **3.** Find the determinant of the map with rows $[0,1]$ and $[1,0]$. Interpret it.
>
> > [!success]- Show solution 3
> > $0(0)-1(1)=-1$.
> >
> > It exchanges coordinates, preserving area while reversing orientation.

## 17 · Independent information, bases and rank

Two measurements of the same quantity in meters and centimeters contain one independent piece of information. Two distances measured in different directions may contain two. Linear algebra lets you make that distinction even in hundreds of dimensions.

### Combining directions

Vectors are independent when the only combination summing to zero has all coefficients zero. Otherwise one can be built from the others.

Redundant input columns can make fitted weights ambiguous.

A real vector space allows addition and real scaling while staying inside the space. The span is everything obtainable by linear combinations.

A basis is an independent spanning set. Its size is the dimension.

The pair $[3,1]$ can be reached by taking three horizontal steps and one vertical step. It can also be reached with two steps along $[1,1]$ and one along $[1,-1]$. The point stayed put. Its coordinates relative to the basis changed.

A linear map respects sums and scaling, $T(au+bv)=aT(u)+bT(v)$.

In column-vector convention the columns of its matrix show where basis vectors land. Applying $A$ and then $B$ produces $BAx$.

### What survives a transformation?

Rank counts independent output directions. The null space contains inputs mapped to zero. For a matrix with $n$ columns, rank plus null-space dimension equals $n$.

Independent directions either contribute to the output or can be chosen to lie in the null space.

A system of equations can therefore be tested for redundancy. Reducing one equation to $0=0$ reveals a redundant constraint. Reducing it to $0=1$ reveals inconsistent measurements. These outcomes are different.

### Worked example · Using elimination to recover two measurements

Solve the following system and explain what makes the second equation informative.

$$
\begin{aligned}2x+y&=7\\4x+3y&=17\end{aligned}
$$

**Step 1.** Match the $x$ coefficients. Twice the first row is $4x+2y=14$.

**Step 2.** Subtract that row from the second.

$$
(4x+3y)-(4x+2y)=17-14
$$

$$
y=3
$$

**Step 3.** Replace $y$ in the first row and solve for $x$.

$$
2x+3=7\quad\Longrightarrow\quad2x=4\quad\Longrightarrow\quad x=2
$$

**Check your reasoning.** The second observation contains an extra $y$ beyond twice the first. That difference let us recover $y$. The check is $4(2)+3(3)=17$.

### More than two axes

A table might describe observations by feature. Stack a separate table for each day and you have a **tensor** with three axes. A shape of $[7,12,4]$ can mean seven days, twelve observations per day and four features per observation. The product $7(12)(4)=336$ counts the measurements. The number of axes and the rank of a matrix answer different questions.

> [!question]- Practice · 3 problems to try on your own
>
> **1.** Eliminate $x$ from $x+2y=8$ and $3x+5y=21$.
>
> > [!success]- Show solution 1
> > Subtract three times the first from the second to get $-y=-3$, so $y=3$.
> >
> > Then $x=8-6=2$.
> >
> > Check $3(2)+5(3)=21$.
>
> **2.** Are $[1,1]$ and $[1,-1]$ independent?
>
> > [!success]- Show solution 2
> > Set $a[1,1]+b[1,-1]=0$.
> >
> > The two equations give $a+b=0$ and $a-b=0$.
> >
> > Adding gives $2a=0$, then $b=0$.
> >
> > They are independent.
>
> **3.** Does the set of points with $y=2x+1$ form a vector subspace? What about $y=2x$?
>
> > [!success]- Show solution 3
> > The first excludes zero, so it fails.
> >
> > The second consists of all multiples of $[1,2]$.
> >
> > Sums and scaled points remain on that line.

## 18 · Eigenvectors, singular values and compression

A matrix can rotate some vectors, stretch others and collapse a direction entirely. Look first for directions that remain on their original line. They reveal the simplest action hidden in a complicated transformation.

### Directions a square matrix preserves

A nonzero vector $v$ satisfying $Av=\lambda v$ is an eigenvector. The scalar $\lambda$ is its eigenvalue.

The transformation keeps the vector on its original line, possibly reversing it or collapsing it to zero.

Solve $\det(A-\lambda I)=0$ to find candidate values for a square matrix.

For the matrix below, the diagonal direction is stretched threefold and the perpendicular diagonal is unchanged.

$$
A=\begin{bmatrix}2&1\\1&2\end{bmatrix}
$$

$$
A\begin{bmatrix}1\\1\end{bmatrix}=\begin{bmatrix}3\\3\end{bmatrix}\qquad A\begin{bmatrix}1\\-1\end{bmatrix}=\begin{bmatrix}1\\-1\end{bmatrix}
$$

The equation $(A-\lambda I)v=0$ needs a nonzero solution. An invertible matrix would force $v=0$. This is why the determinant of $A-\lambda I$ must vanish.

### When input and output have different dimensions

SVD writes a real matrix as $A=U\Sigma V^\top$.

In the full form $V^\top$ reorients the input, the rectangular diagonal matrix $\Sigma$ stretches along perpendicular axes and $U$ reorients the output.

The nonnegative stretches are singular values. Their squares are eigenvalues of $A^\top A$.

For a diagonal matrix with entries 5 and 1, replacing the smaller stretch by zero keeps a horizontal input intact relative to its previous output, but loses every vertical contribution. Compression is useful when the loss is small for the observations we care about.

### Principal component analysis

PCA finds perpendicular directions of greatest variation in centered observations.

Subtract column means, then take an SVD of the centered data matrix with observations in rows.

The first right singular vector gives the direction maximizing the sum of squared projections among unit directions.

To see why centering matters, imagine three points close to one another but far from the origin. Before centering, their shared offset can dominate their differences. Subtracting their mean makes the directions of variation visible.

### Worked example · Can two coordinates be replaced by one?

Compress the points $(1,1),(2,2),(3,3)$ onto a line through their mean and show how to recover the final point.

**Step 1.** Average the two coordinates separately. Subtract the resulting point from each observation.

$$
\mu=(2,2)\qquad (-1,-1),\ (0,0),\ (1,1)
$$

**Step 2.** All centered points lie on the same diagonal. Choose a unit vector in that direction.

$$
u=\frac{(1,1)}{\sqrt2}
$$

**Step 3.** Dot each centered point with $u$ to get one signed coordinate.

$$
-\sqrt2,\quad0,\quad\sqrt2
$$

**Step 4.** Recover the last point by multiplying its coordinate by $u$ and restoring the mean.

$$
\sqrt2\,u+\mu=(1,1)+(2,2)=(3,3)
$$

**Check your reasoning.** The perpendicular direction has zero variation in these data. Real measurements usually have some variation there. Discarding it would then lose information.

> [!question]- Practice · 3 problems to try on your own
>
> **1.** Is translation by $[1,2]$ linear? Give the shortest decisive test.
>
> > [!success]- Show solution 1
> > Zero is sent to $[1,2]$, violating $T(0)=0$.
> >
> > Translation is affine.
> >
> > Combining purely linear network layers without an activation would still leave a linear map.
>
> **2.** Use the matrix with rows $[2,1]$ and $[1,2]$. What happens after three applications to $(1,1)$? Why must an eigenvector be nonzero?
>
> > [!success]- Show solution 2
> > Repeated scaling gives $3^3(1,1)=(27,27)$.
> >
> > Zero satisfies the equation for every scalar, so it would not identify any particular direction.
>
> **3.** For a $100\times80$ matrix, how many values are stored in two rank-4 factors of shapes $100\times4$ and $4\times80$ if scales are folded into a factor?
>
> > [!success]- Show solution 3
> > $400+320=720$ values instead of 8,000.
> >
> > That is 9% of the original.
> >
> > The approximation quality depends on how much the discarded directions matter.

# Part IV · Probability and statistics

## 19 · Counting possible outcomes

A probability begins with a description of what could happen. Toss two coins and record them in order. The possibilities are two heads, two tails, heads then tails, and tails then heads. Grouping the two mixed results together does not remove one of the ways to get them.

### Events and the sample space

A random experiment has a collection of possible outcomes, called its sample space. An event is a subset of those outcomes.

A probability model assigns chances before the outcome is observed.

It can describe uncertainty even when the recorded sound already exists and we have not yet listened.

A set contains distinct elements. $x\in A$ means membership.

$A\cup B$ includes either event, $A\cap B$ includes both and $A^c$ means outside $A$ within the sample space. The empty set $\varnothing$ has no elements.

| First toss | Second toss | Number of heads |
|---|---|---:|
| Heads | Heads | 2 |
| Heads | Tails | 1 |
| Tails | Heads | 1 |
| Tails | Tails | 0 |

A random variable maps each outcome to a number. Uppercase $X$ names the rule. Lowercase $x$ usually denotes an observed or proposed value.

A discrete variable takes separated values. A continuous model allows an interval of values.

With fair independent coins each row has chance $1/4$. The three possible counts therefore have probabilities $1/4,1/2,1/4$. The probability of exactly one head is twice the probability of two heads.

### Combining events

Probabilities are nonnegative, and the whole space has probability one. Complementary events add to one.

For overlapping events, $P(A\cup B)=P(A)+P(B)-P(A\cap B)$ because the overlap was counted twice.

Events are independent if $P(A\cap B)=P(A)P(B)$.

Knowing one happened then leaves the other's chance unchanged when the conditioning event is possible. Mutually exclusive events cannot occur together.

Two mutually exclusive events with positive probabilities are dependent.

For example, drawing two red markers from a bag of two red and one blue is easier if the first draw is replaced. With replacement the chance is $(2/3)(2/3)$. Without replacement, a red first draw leaves only one red among two markers, giving $(2/3)(1/2)$.

### When the possibilities are too numerous to list

Multiply the number of choices at successive steps when each step offers the stated number. $n!$ means $n(n-1)\cdots1$ with $0!=1$.

Ordered choices without replacement give $n!/(n-k)!$. If order is irrelevant, divide by the $k!$ rearrangements, giving $\binom nk$.

### Worked example · Choosing pairs without counting them twice

Five people attend a meeting. Each person shakes hands with every other person once. How many handshakes occur?

**Step 1.** Choose a first person and then a different second person.

$$
5\times4=20
$$

**Step 2.** Each pair was counted in both orders. The greeting from A to B and the greeting from B to A are one handshake.

$$
\frac{20}{2}=10
$$

**Step 3.** Check by letting the first person greet four others, the next greet the remaining three, and so on.

$$
4+3+2+1=10
$$

**Check your reasoning.** If you were choosing a chair and a deputy, the assignments would be different when reversed. In that case all 20 ordered choices would count.

> [!question]- Practice · 3 problems to try on your own
>
> **1.** How many groups of three can be formed from six? How many length-three sequences from six symbols if repetition is allowed?
>
> > [!success]- Show solution 1
> > $\binom63=6(5)(4)/(3(2)(1))=20$.
> >
> > With repetition and order there are $6^3=216$ sequences.
>
> **2.** If $P(A)=0.4$, $P(B)=0.5$ and $P(A\cap B)=0.1$, are they independent?
>
> > [!success]- Show solution 2
> > Independence would give $0.4(0.5)=0.2$.
> >
> > The actual overlap is 0.1, so no.
> >
> > Nearby windows from one recording often share information too.
>
> **3.** Let $X$ count heads. For two fair independent flips, find $P(X\ge1)$ and $P(X=1)$.
>
> > [!success]- Show solution 3
> > Three outcomes give at least one head, so $3/4$.
> >
> > Two give exactly one, so $2/4=1/2$.

## 20 · Conditional probability and Bayes’ theorem

An underwater microphone records a sound. A detector raises an alert. You want to know how likely it is that the recording contains an orca call. Knowing that the detector catches most calls is only part of the answer.

### Changing the denominator

$P(A\mid B)$ means the chance of $A$ among cases where $B$ happened. Restrict the denominator to $B$. The definition $P(A\mid B)=P(A\cap B)/P(B)$ requires $P(B)>0$.

In the fraction below, the top counts cases with both properties. The denominator tells you which group is being examined.

$$
P(A\mid B)=\frac{P(A\cap B)}{P(B)}
$$

Multiplying by $P(B)$ recovers the overlap. Starting with the other conditional probability gives the same overlap.

$$
P(A\mid B)P(B)=P(A\cap B)=P(B\mid A)P(A)
$$

Divide the outer expressions by $P(B)$ to obtain Bayes’ theorem.

$$
\boxed{P(A\mid B)=\frac{P(B\mid A)P(A)}{P(B)}}
$$

The prior $P(A)$ measures the initial chance. The posterior $P(A\mid B)$ incorporates the evidence $B$. For rare events, a table of actual counts often makes the formula clearer.

### Worked example · How often is the alert correct?

Suppose 1% of 10,000 recording windows contain calls. The detector finds 90% of calls. It also alerts on 5% of windows without calls. Find the probability that an alert is real.

**Step 1.** Separate the two populations before applying either detector rate.

$$
10000(0.01)=100\quad\text{calls}\qquad10000-100=9900\quad\text{noncalls}
$$

**Step 2.** Compute alerts separately in each group.

$$
100(0.90)=90\qquad9900(0.05)=495
$$

**Step 3.** Fill in the remainders so both row totals agree.

| Actual condition | Alert | No alert | Total |
|---|---:|---:|---:|
| Call | 90 | 10 | 100 |
| No call | 495 | 9,405 | 9,900 |
| Total | 585 | 9,415 | 10,000 |

**Step 4.** Restrict attention to the alert column. Only 90 of those 585 windows contain a call.

$$
P(\text{call}\mid\text{alert})=\frac{90}{585}\approx\boxed{15.38\%}
$$

**Check your reasoning.** Reading across the first row gives 90%. Reading down the first column gives about 15%. Both answers are correct for different questions.

### When accuracy hides the event of interest

True positives (TP) are correct alerts. False positives (FP) are false alerts. False negatives (FN) are missed cases. True negatives (TN) are correct rejections.

Accuracy counts all correct decisions. Precision asks how many alerts were real. Recall asks how many real events were found.

$$
\text{Precision}=\frac{TP}{TP+FP}\qquad\text{Recall}=\frac{TP}{TP+FN}
$$

The harmonic mean of these two rates, called F1, can be calculated as $2TP/(2TP+FP+FN)$. In the table it is $180/685\approx0.263$. A field observer might instead choose the highest recall available within a daily alert limit.

> [!question]- Practice · 3 problems to try on your own
>
> **1.** Of 100 clips, 20 have calls, 30 raise alerts and 15 do both. How many calls were missed? What fraction of clips without a call raised an alert?
>
> > [!success]- Show solution 1
> > Misses are $20-15=5$.
> >
> > False alerts are $30-15=15$ among $100-20=80$ clips without calls.
> >
> > The false-positive rate is $15/80=18.75\%$.
>
> **2.** Assume 90% detection and a 5% false-positive rate. Suppose 10% of the 10,000 windows contain calls. What fraction of alerts are real?
>
> > [!success]- Show solution 2
> > There are 900 true alerts and $9000(0.05)=450$ false ones.
> >
> > The fraction becomes $900/1350=2/3$.
> >
> > Changing prevalence alone can substantially change the experience of a person reviewing alerts.
>
> **3.** Use the 10,000-window example from this chapter. An always-silent model reports no calls. What are its accuracy and recall? Which model should an observer choose?
>
> > [!success]- Show solution 3
> > Silence achieves $9900/10000=99\%$ accuracy but zero recall.
> >
> > Precision has zero denominator and needs an explicit convention.
> >
> > Choose by missed-event cost and review capacity.
> >
> > Plot recall against false alerts per hour at validation thresholds before testing.

## 21 · Expected value, variance and distributions

A single prediction may be uncertain even when the average across many observations is quite predictable. A distribution describes both typical outcomes and how much room there is for surprises.

### Assigning weights to outcomes

A probability mass function assigns probability to each allowed value and sums to one.

The cumulative distribution $F(x)=P(X\le x)$ accumulates mass up to and including $x$.

The expectation of a discrete variable is the probability-weighted mean $\mathbb E[X]=\sum_x xP(X=x)$ when the sum exists.

It describes a long-run average under the model. It may never occur as an individual outcome.

If a review takes one minute with probability 0.8 and six minutes otherwise, its expected duration is $0.8(1)+0.2(6)=2$ minutes. None of the individual reviews has to take exactly two minutes.

### Measuring spread

Averaging signed deviations from the mean always gives zero. One way to keep their sizes from canceling is to square them. Variance is the weighted average of the squared deviations. Taking its square root brings us back to the original units.

$$
\mu=\mathbb E[X]\qquad\operatorname{Var}(X)=\mathbb E[(X-\mu)^2]\qquad\sigma=\sqrt{\operatorname{Var}(X)}
$$

Expanding the square and using $\mathbb E[X]=\mu$ gives a second formula.

$$
\mathbb E[X^2]-2\mu\mathbb E[X]+\mu^2=\mathbb E[X^2]-\mu^2
$$

### Worked example · Two distributions with the same mean

One trip always lasts four minutes. Another takes two or six minutes with equal probability. Compare their typical durations and spreads.

**Step 1.** Compute the second trip's expected time.

$$
\mu=\frac12(2)+\frac12(6)=4
$$

**Step 2.** Subtract the mean, then square. Keep those steps separate so the signs are clear.

| Duration | Deviation | Squared deviation | Weighted contribution |
|---:|---:|---:|---:|
| 2 | −2 | 4 | 2 |
| 6 | 2 | 4 | 2 |

**Step 3.** Add the contributions and return to minutes.

$$
\operatorname{Var}(X)=2+2=4\ \mathrm{min}^2\qquad \sigma=\sqrt4=2\ \mathrm{min}
$$

**Check your reasoning.** Both trips average four minutes. The constant trip has standard deviation zero. The variable trip has standard deviation two minutes.

### When values fill an interval

For an ordinary continuous density, probability is area under a nonnegative curve whose total area is one. A single exact point has zero width and zero probability.

Density height can exceed one. Integration later in the book gives a general way to compute areas.

In a discrete uniform model each of $n$ outcomes receives $1/n$.

In a continuous uniform model on $[a,b]$ with $b>a$, equal lengths have equal probabilities and the density is $1/(b-a)$.

For a uniform position between 2 and 12, the density is $1/10$. The interval from 4 to 7 has length 3, so its probability is $3/10$. If you sample instants uniformly from recordings of different lengths, longer recordings supply more examples.

> [!question]- Practice · 3 problems to try on your own
>
> **1.** A missed call has cost 8 units and a false alarm costs 1. Which is cheaper in expectation when the probability of a call is 0.2 and correct actions cost zero?
>
> > [!success]- Show solution 1
> > Alerting costs $1(0.8)=0.8$ on average.
> >
> > Staying silent costs $8(0.2)=1.6$.
> >
> > Under those assumed costs, alert.
>
> **2.** Let $X$ be equally likely to equal 2 or 6. If $Y=3X+10$, find its mean, variance and standard deviation for the same $X$.
>
> > [!success]- Show solution 2
> > Values become 16 and 28.
> >
> > The mean is 22.
> >
> > Deviations are $-6,+6$, so variance is 36 and standard deviation 6.
> >
> > Translation changes the center, scaling changes the spread.
>
> **3.** Two files last 10 and 90 minutes. Compare the chance of choosing the short file under uniform file selection versus uniform instant selection.
>
> > [!success]- Show solution 3
> > Uniform files gives $1/2$.
> >
> > Uniform instants gives $10/(10+90)=1/10$.
> >
> > Your sampling procedure determines which population the model sees.

## 22 · Choosing a probability model

The most useful clue is what you are counting. A fixed number of opportunities suggests one model. A count during a fixed amount of time suggests another. A continuous measurement with many small sources of variation may suggest a third.

### Successes in a fixed number of trials

A Bernoulli variable is 1 with probability $p$ and 0 otherwise. A binomial count sums $n$ independent Bernoulli trials with the same $p$.

Exactly $k$ successes have probability $\binom nk p^k(1-p)^{n-k}$ because every arrangement has the same probability.

To see where the formula comes from, consider exactly two successes in three trials. The possible orders are success-success-failure, success-failure-success and failure-success-success. Each order has probability $p^2(1-p)$.

$$
P(X=2)=3p^2(1-p)
$$

The number of arrangements becomes $\binom nk$ for a general count. The independence and common-probability assumptions are doing real work here.

### Worked example · At least one success

An event has a 20% chance of occurring on each of four independent trials. Find the chance it occurs at least once.

**Step 1.** Identify the only outcome excluded by “at least once.” It must fail on all four trials.

$$
P(\text{one failure})=1-0.2=0.8
$$

**Step 2.** Multiply the four failure probabilities.

$$
P(\text{all fail})=(0.8)^4=0.4096
$$

**Step 3.** Take the complement.

$$
P(\text{at least one})=1-0.4096=\boxed{0.5904}
$$

**Check your reasoning.** Adding four probabilities of 0.2 counts some outcomes more than once. Calculating the complement avoids that overlap.

### Counts in a fixed interval

A Poisson model describes event counts over a fixed exposure under assumptions such as independent increments and a constant average rate.

With expected count $\lambda$, $P(X=k)=e^{-\lambda}\lambda^k/k!$. Its mean and variance are both $\lambda$.

At two events per hour a half-hour interval has expected count one. The chance of zero events in that interval is $e^{-1}\approx0.368$. Clustering in bursts is a reason to question the model.

### Continuous measurements near a center

A normal distribution is a symmetric bell curve described by mean $\mu$ and positive standard deviation $\sigma$.

A z-score $z=(x-\mu)/\sigma$ measures distance from the mean in standard deviations.

In a normal model roughly 68% lie within one and 95% within two standard deviations.

Subtracting the mean centers a measurement. Dividing by its standard deviation expresses its size in units of the spread. A height of 60 in a group with mean 50 and standard deviation 5 has $z=2$. This conversion alone cannot make a skewed distribution symmetric.

> [!question]- Practice · 3 problems to try on your own
>
> **1.** Use three independent trials with success probability 0.8 each. Find the probability of at least one success and explain why the formula can fail for overlapping clips.
>
> > [!success]- Show solution 1
> > Subtract the chance of zero successes, $1-(0.2)^3=0.992$.
> >
> > Overlapping clips can contain the same event, violating independence.
>
> **2.** Recover $x$ for $z=-1.5$, $\mu=100$ and $\sigma=8$. Would the 95% rule be universal?
>
> > [!success]- Show solution 2
> > Invert the formula, $x=\mu+z\sigma=100-12=88$.
> >
> > The rule depends on an approximately normal shape.
>
> **3.** Assume a Poisson process averaging two events per hour. What is the chance of at least one event in a full hour?
>
> > [!success]- Show solution 3
> > For one hour $\lambda=2$.
> >
> > Subtract the zero count, $1-e^{-2}\approx0.865$.
> >
> > This calculation is conditional on the assumed process.

## 23 · From a sample to a population

Two questions sound almost identical. How spread out are these particular numbers? How spread out is the larger population they came from? One describes a known collection. The other estimates something unobserved.

### Where is the middle?

The population is what you want to make a claim about. The sample is what you observed. A population parameter is a fixed property you want to know.

A sample statistic estimates it. The sampling unit matters more than the file count.

The mean is the sum divided by count.

The median is the middle sorted value, averaging the two middle values for even counts. The mode is a most frequent value. There can be several modes.

For the sorted values $1,2,2,3,42$, the mean is 10, the median is 2 and the mode is 2. The largest value changes the mean substantially. Depending on your question that may be exactly what you want.

A histogram counts observations in intervals called bins. Quantiles mark positions in sorted data. The first and third quartiles locate the lower and upper quarters.

The interquartile range is $Q_3-Q_1$. Several interpolation conventions exist.

An outlier is unusually distant under a chosen comparison.

One screening rule flags values below $Q_1-1.5\,\mathrm{IQR}$ or above $Q_3+1.5\,\mathrm{IQR}$. Flagging starts an investigation.

An extreme value may be the phenomenon of interest.

### Worked example · Why two variance formulas give different answers

Consider the observations $2,4,6$. Find their variance as a complete population and their sample variance as an estimate of a larger population's variance.

**Step 1.** Find the center and all squared distances from it.

$$
\bar x=\frac{2+4+6}{3}=4
$$

$$
(2-4)^2+(4-4)^2+(6-4)^2=4+0+4=8
$$

**Step 2.** For the complete equally weighted collection, divide by the number of values.

$$
\sigma^2=\frac83\approx2.667
$$

**Step 3.** For the usual unbiased sample variance, divide by one fewer.

$$
s^2=\frac{8}{3-1}=4
$$

**Check your reasoning.** Both calculations use the same distances. The purpose of the estimate determines which denominator to use.

### Where the missing degree of freedom went

The deviations from a sample's own mean sum to zero. Once you know all but one, the last is determined. Also, the sample mean is chosen from these very observations and tends to be closer to them than the unknown population mean.

Estimator bias is $\mathbb E[\hat\theta]-\theta$. A biased estimator systematically misses its target across repeated samples.

For independent observations with common mean and finite variance, dividing squared deviations from the sample mean by $n-1$ gives unbiased sample variance.

The exact reason for the correction follows from this identity.

$$
\sum_i(x_i-\bar x)^2=\sum_i(x_i-\mu)^2-n(\bar x-\mu)^2
$$

The cross term vanishes because the deviations from $\bar x$ sum to zero. Under independent sampling with common mean and variance, the two terms on the right have expectations $n\sigma^2$ and $\sigma^2$. Their difference is $(n-1)\sigma^2$. That is the quantity we divide by $n-1$.

> [!question]- Practice · 3 problems to try on your own
>
> **1.** You want performance on unseen microphones. Should you split by random windows or by microphone?
>
> > [!success]- Show solution 1
> > Hold out whole microphones.
> >
> > If neighboring devices record the same events, group those events as well.
> >
> > Choose a split that reflects the actual deployment question.
>
> **2.** Take medians of the two halves for the quartiles. Find the median and IQR of $1,1,2,2,3,3,8,9$.
>
> > [!success]- Show solution 2
> > Overall median is $(2+3)/2=2.5$.
> >
> > The half medians are 1.5 and 5.5.
> >
> > IQR is $5.5-1.5=4$.
>
> **3.** Find sample variance of $2,4,6$. What if these are the entire equally weighted population?
>
> > [!success]- Show solution 3
> > Mean is 4.
> >
> > The squared deviations total 8, giving sample variance $8/2=4$ or population variance $8/3$.
> >
> > The two calculations answer different questions.

## 24 · Association, prediction and cause

If the larger values of one quantity tend to come with larger values of another, points on a scatter plot slope upward. To quantify that idea, first move the center of the cloud to the origin. Now a pair of positive deviations and a pair of negative deviations both give a positive product.

### From paired deviations to a scale-free measure

Covariance averages products of deviations. Positive values mean two quantities tend to move together around their means.

For paired sample data, $s_{xy}=\sum_i(x_i-\bar x)(y_i-\bar y)/(n-1)$ for $n>1$. Bars denote sample means.

Pearson correlation divides covariance by the two positive standard deviations, $r=s_{xy}/(s_xs_y)$. It ranges from $-1$ to 1 and measures linear association.

It is undefined for a constant variable.

A strong association can arise from a common cause. Lower detection counts on noisy days could mean fewer calls, more calls obscured by noise, or both. The measurement procedure is part of the problem.

### Choosing a line

A residual here means observed height minus predicted height. For a straight line $\hat y=a+bx$, the least-squares fit chooses the slope and intercept that minimize the sum of squared residuals. Here is the arithmetic. We derive the rule after partial derivatives.

$$
b=\frac{\sum_i(x_i-\bar x)(y_i-\bar y)}{\sum_i(x_i-\bar x)^2}\qquad a=\bar y-b\bar x
$$

The numerator measures how the two quantities change together. The denominator measures how much horizontal variation is available. If all $x$ values agree, the measurements cannot identify a slope.

### Worked example · Fitting a line by hand

Find the least-squares line for the points $(1,2),(2,3),(3,7)$.

**Step 1.** Calculate the two means.

$$
\bar x=2\qquad\bar y=4
$$

**Step 2.** Center each pair and complete the two columns needed for the slope.

| $x$ | $y$ | $x-2$ | $y-4$ | Product | Squared horizontal deviation |
|---:|---:|---:|---:|---:|---:|
| 1 | 2 | −1 | −2 | 2 | 1 |
| 2 | 3 | 0 | −1 | 0 | 0 |
| 3 | 7 | 1 | 3 | 3 | 1 |

**Step 3.** Sum the last two columns, divide and recover the intercept.

$$
b=\frac{2+0+3}{1+0+1}=2.5\qquad a=4-2.5(2)=-1
$$

**Step 4.** Check the residuals using $\hat y=-1+2.5x$.

$$
(2-1.5)+(3-4)+(7-6.5)=0
$$

**Check your reasoning.** The residuals sum to zero because the fitted line includes an intercept. Their squares still sum to 1.5. The fit is imperfect.

### More than one input

Several features give $\hat y=b+w_1x_1+w_2x_2+\cdots$.

A coefficient describes the fitted change for a unit increase while other inputs stay fixed. Perfectly redundant columns can prevent unique coefficients.

A causal question asks what would change under an intervention.

An association alone can arise from a common cause, reverse direction, selection or chance. A confounder influences both the proposed cause and the outcome.

A controlled comparison can isolate part of the problem. For example, add recorded background noise to copies of the same archived clips and compare detection rates. This can measure masking while leaving the original animal behavior unchanged.

> [!question]- Practice · 3 problems to try on your own
>
> **1.** For $x=(-1,0,1)$ and $y=(1,0,1)$ find the correlation. Is there a relationship?
>
> > [!success]- Show solution 1
> > The mean of $x$ is zero.
> >
> > Products with deviations in $y$ cancel by symmetry, so covariance and correlation are zero.
> >
> > Nevertheless $y=x^2$ exactly.
> >
> > A curved relationship can escape a linear summary.
>
> **2.** Suppose vessel noise is associated with fewer detected calls. How could you investigate measurement masking without changing the animals' environment?
>
> > [!success]- Show solution 2
> > Use labeled archived clips.
> >
> > Mix in recorded background noise offline at known levels and rescore the same calls.
> >
> > This tests detector sensitivity.
> >
> > It cannot establish a causal effect on animal behavior.
>
> **3.** For the linear model $t=b+w_1n+w_2m$, consider this question. If $m=2n$ in every observed run, which combination of coefficients can be learned?
>
> > [!success]- Show solution 3
> > Substitute to obtain $b+(w_1+2w_2)n$.
> >
> > Only the combination $w_1+2w_2$ is identifiable from that variation.
> >
> > Collect runs that vary file count independently.

## 25 · Uncertainty, intervals and evidence

If you drew another sample, you would probably get a different mean. That is the source of sampling uncertainty. To reason about it, imagine repeating the whole study, collecting one mean from each repetition.

### Two different kinds of spread

For independent identically distributed observations with a finite expected absolute value, the sample mean approaches the population expectation as sample size grows.

Individual estimates can still move away from the truth temporarily.

The standard deviation of **individual observations** measures their variability. The standard error of **their mean** measures how much the mean would vary across samples. Independent observations with common variance $\sigma^2$ give a sum with variance $n\sigma^2$. Dividing that sum by $n$ divides the variance by $n^2$.

$$
\operatorname{Var}(\bar X)=\frac{n\sigma^2}{n^2}=\frac{\sigma^2}{n}\qquad SE(\bar X)=\frac{\sigma}{\sqrt n}
$$

The **central limit theorem** explains why, under independent identical sampling with finite positive variance, standardized means become approximately normal as sample size increases. The original data need not look normal. Dependence and highly skewed observations deserve particular care.

### Worked example · Estimating a population mean

A representative sample of 100 independent measurements has mean 20 and sample standard deviation 5. Assuming the normal approximation is adequate, build an approximate 95% confidence interval.

**Step 1.** Estimate the standard error using the sample spread.

$$
SE\approx\frac{5}{\sqrt{100}}=0.5
$$

**Step 2.** The middle 95% of a standard normal distribution extends about 1.96 standard deviations to either side. Translate this into a margin.

$$
1.96(0.5)=0.98
$$

**Step 3.** Subtract and add the margin.

$$
[20-0.98,\ 20+0.98]=\boxed{[19.02,\ 20.98]}
$$

**Check your reasoning.** The interval concerns the population mean. Under repeated use with the assumptions satisfied, about 95% of intervals produced by this method cover the fixed true mean. Individual values can lie far outside it.

### Testing an explanation

A null hypothesis describes a reference explanation. A test statistic measures departure from it. Specify the alternative and rejection rule before looking at outcomes.

A p-value is the probability under the null model of an outcome at least as extreme in the specified direction or directions.

If two methods have independent, equally likely wins with no ties, the probability that a specified method wins all five trials is $1/32$. If either sweep would count as extreme, the probability becomes $2/32$. Choosing which test to use after seeing the winner changes the reasoning.

Choose a threshold $\alpha$ before testing. Reject the null if the chosen rule gives $p\le\alpha$.

The threshold controls long-run false rejection under correct assumptions. A p-value does not give the probability that the null is true.

Report the size of a change in useful units alongside uncertainty. Absolute and relative changes have different denominators.

For a rate, give the amount of exposure too.

For small samples, the choice of interval also matters. A Student t interval is commonly used for a mean from independent approximately normal observations with unknown variance. For proportions near zero or one, a plain normal interval can behave poorly.

### Design before calculation

Define the unit of comparison, baseline, primary measure and stopping rule before experimenting.

Randomize assignments when possible, keep a test set separate and compare methods on the same examples.

An ablation removes or changes one component to estimate its contribution.

When comparing two methods on audio, a recording day may be a better independent unit than a window. Compare methods on the same days and keep each day's paired result. Reporting only an average can hide a method that fails consistently at one site.

> [!question]- Practice · 3 problems to try on your own
>
> **1.** Will more clips from only quiet mornings produce a reliable estimate for noisy evenings?
>
> > [!success]- Show solution 1
> > No.
> >
> > The sample mean may converge accurately for quiet mornings while remaining unrepresentative of evenings.
> >
> > Gather data from the conditions you want to describe.
>
> **2.** Assume independent trials with two equally likely outcomes and no ties. What is the two-sided probability of a clean sweep in six independent fair trials?
>
> > [!success]- Show solution 2
> > Each direction has probability $1/64$.
> >
> > Their sum is $2/64=0.03125$.
> >
> > This assumes the six trials were specified ahead of time.
>
> **3.** A Bonferroni rule divides the total target by the number of tests. What cutoff for ten tests at family level 0.05? Does $p=0.01$ pass?
>
> > [!success]- Show solution 3
> > The cutoff is $0.05/10=0.005$.
> >
> > Since 0.01 exceeds it, no.
> >
> > Failing to reject also does not establish the models are equivalent.

# Part V · Calculus

## 26 · From average change to a limit

A distance of 100 kilometers in two hours gives an average speed of 50 kilometers per hour. A speedometer can show 30 at one instant and 70 at another. How can we talk about change at a single instant if we need two observations to divide a distance by time?

The central idea is to make the interval smaller and follow the **rate**. The change in distance and the change in time can both approach zero while their ratio approaches a useful number.

### A line through two points

A rate divides a change in output by the corresponding nonzero change in input. For a curve, the average slope from $a$ to $b$ is $(f(b)-f(a))/(b-a)$.

Graphically this is the slope of a straight line through two points, called a secant.

Take $f(x)=x^2$ and start at $x=3$. The height is 9. Move to $3.1$ and the new height is $9.61$. The change in height is 0.61 over a horizontal step of 0.1. The rate is 6.1.

| Horizontal step $h$ | New input | New height | Change in height | Change divided by $h$ |
|---:|---:|---:|---:|---:|
| 1 | 4 | 16 | 7 | 7 |
| 0.1 | 3.1 | 9.61 | 0.61 | 6.1 |
| 0.01 | 3.01 | 9.0601 | 0.0601 | 6.01 |
| −0.01 | 2.99 | 8.9401 | −0.0599 | 5.99 |

A limit describes what outputs approach as inputs get close to a chosen point. The function may even be undefined at the point itself.

Look from both sides before claiming a two-sided limit.

### Worked example · Finding the exact destination of those slopes

Determine the limiting rate of change of $x^2$ at 3 without guessing from a rounded table.

**Step 1.** Write the new input as $3+h$. Subtract the old height and divide by the step. At this stage $h$ must be nonzero.

$$
\frac{(3+h)^2-9}{h}
$$

**Step 2.** Expand the square. The two cross terms each contribute $3h$.

$$
\frac{9+6h+h^2-9}{h}=\frac{6h+h^2}{h}
$$

**Step 3.** Factor the numerator before canceling.

$$
\frac{h(6+h)}h=6+h
$$

**Step 4.** Ask where this last expression goes as the step shrinks from either side.

$$
\lim_{h\to0}(6+h)=\boxed{6}
$$

**Check your reasoning.** The original fraction at $h=0$ would be $0/0$, which is undefined. A limit uses nearby values. Every slope in the table equals 6 plus the signed step.

### Continuity versus a corner

A function is continuous at $a$ if its value exists, its two-sided limit exists for an interior point and that limit equals $f(a)$.

A sharp corner can still be continuous. A jump breaks continuity.

The absolute value graph touches zero from both sides. Yet its slope on the left is $-1$ and its slope on the right is 1. A continuous curve can lack a unique slope.

### What a formal limit promises

Read $\lim_{x\to a}f(x)=L$ as “the limit of f of x as x approaches a is L.” Formally, for every desired output tolerance $\varepsilon>0$, there exists an input tolerance $\delta>0$ such that $0<|x-a|<\delta$ ensures $|f(x)-L|<\varepsilon$.

The allowed input distance can depend on your desired output accuracy.

For $f(x)=2x+1$ near 3, rewrite the output error as $|2x+1-7|=2|x-3|$. Whatever positive output tolerance someone chooses, choosing the input tolerance half that large works. In symbols, set $\delta=\varepsilon/2$. The order matters. You must be able to meet any requested accuracy.

> [!question]- Practice · 3 problems to try on your own
>
> **1.** Use $f(x)=x^2$. Compute the slope from 2 to 3 and from 2.9 to 3. What value do the slopes seem to approach from the left?
>
> > [!success]- Show solution 1
> > The first gives $(9-4)/1=5$.
> >
> > The second gives $(9-8.41)/0.1=5.9$.
> >
> > The slopes approach 6 as the left point nears 3.
>
> **2.** Estimate $(x^2-4)/(x-2)$ as $x$ approaches 2. What is the value at exactly 2 in the original expression?
>
> > [!success]- Show solution 2
> > Factor the numerator as $(x-2)(x+2)$.
> >
> > Away from 2 the ratio is $x+2$, so the limit is 4.
> >
> > The original expression has no value at 2.
>
> **3.** Is $|x|$ continuous at zero? Does it have the same slope from both sides?
>
> > [!success]- Show solution 3
> > Both sides approach zero, its actual value.
> >
> > The left slope is $-1$ and the right slope is 1.
> >
> > Continuity alone does not guarantee differentiability.

## 27 · Derivatives and the rules for combining them

The calculation at 3 can be repeated at any point. Instead of producing a single slope, it produces a new function that returns the slope wherever you evaluate it.

### Deriving the square rule

A derivative is the limiting slope of the secant as the two points merge.

Read $f'(x)$ as “f prime of x” and $dy/dx$ as “the derivative of y with respect to x.” The tangent line has this local slope.

$$
f'(x)=\lim_{h\to0}\frac{f(x+h)-f(x)}h
$$

For $f(x)=x^2$, leave the starting input as a letter.

$$
\frac{(x+h)^2-x^2}{h}=\frac{2xh+h^2}{h}=2x+h
$$

The limit as $h$ approaches zero is $2x$. At $x=3$ it returns the earlier answer of 6. At $x=-3$ it gives $-6$. The same height can have opposite slopes.

### Why the power rule works

For positive whole $n$, $(x^n)'=nx^{n-1}$.

In expanding $(x+h)^n$, the constant term cancels and there are $n$ ways to pick one $h$ from the factors.

Terms containing at least two copies of $h$ vanish after division by $h$ and taking the limit. The rule extends to real powers on $x>0$.

For the cube, $(x+h)^3=x^3+3x^2h+3xh^2+h^3$. Subtract $x^3$, divide by $h$, then let $h$ approach zero. Only $3x^2$ remains.

| Function | Derivative | Reason |
|---|---|---|
| $7$ | $0$ | Its height never changes |
| $3x$ | $3$ | Each input unit adds three |
| $x^4$ | $4x^3$ | Power rule |
| $3x^4-2x+7$ | $12x^3-2$ | Add the slopes, keeping fixed multipliers |

### When two varying quantities multiply

If both factors vary, each contributes a change.

Expanding $(u+\Delta u)(v+\Delta v)-uv$ gives $v\Delta u+u\Delta v+\Delta u\Delta v$. After dividing by the input step and taking the limit, the last term vanishes.

Thus $(uv)'=u'v+uv'$.

A rectangle makes this intuitive. If one edge grows, you add a strip. When both edges grow, you add two strips and a tiny corner. The two strips account for the two terms in the derivative.

### Worked example · Deriving the quotient rule and using it

Find the derivative of $y=x/(x+1)$ for $x\ne-1$.

**Step 1.** Start with a general quotient $y=u/v$. Undo division so the product rule applies.

$$
yv=u\quad\Longrightarrow\quad y'v+yv'=u'
$$

**Step 2.** Isolate the unknown slope, then put $u/v$ back in place of $y$.

$$
y'=\frac{u'-yv'}{v}=\frac{u'v-uv'}{v^2}
$$

**Step 3.** For our fraction, $u=x$ and $v=x+1$. Each derivative equals 1.

$$
y'=\frac{1(x+1)-x(1)}{(x+1)^2}=\boxed{\frac1{(x+1)^2}}
$$

**Check your reasoning.** Rewrite the original as $1-1/(x+1)$. As $x$ gets large and positive the graph flattens toward 1, consistent with the small positive slope.

> [!question]- Practice · 3 problems to try on your own
>
> **1.** Use the difference quotient to differentiate $f(x)=4x-7$. What becomes of the constant?
>
> > [!success]- Show solution 1
> > The difference is $4(x+h)-7-(4x-7)=4h$.
> >
> > Divide by $h$ to get 4.
> >
> > The limit remains 4 because the constant canceled.
>
> **2.** Differentiate $x^{-1}$ for $x>0$ and $\sqrt x$ for $x>0$. Evaluate both derivatives at 4.
>
> > [!success]- Show solution 2
> > The slopes are $-x^{-2}$ and $\tfrac12x^{-1/2}$.
> >
> > At 4 they are $-1/16$ and $1/4$.
>
> **3.** Differentiate $x^2(x+3)$ two ways.
>
> > [!success]- Show solution 3
> > Product rule gives $2x(x+3)+x^2=3x^2+6x$.
> >
> > Expanding first gives $x^3+3x^2$, whose derivative agrees.

## 28 · The chain rule and familiar curves

Suppose one unit of movement in a dial changes a reading by three units. Near the current reading, one unit of reading changes the output by four units. A small change of the dial is magnified twice. The local combined rate is $3\times4=12$.

### Inside first for values, outside first for slopes

When $y=g(u)$ and $u=f(x)$, a small change in $x$ gets scaled once by $f'$ and again by $g'$. Multiply the local sensitivities, $dy/dx=(dy/du)(du/dx)$.

Evaluate the outer derivative at the actual inner value.

For $y=(3x+1)^2$, the inside is $u=3x+1$. The outside rule is $y=u^2$. Before substituting for $u$, the derivative reads

$$
\frac{dy}{dx}=\frac{dy}{du}\frac{du}{dx}=2u(3)=6(3x+1)
$$

The inner factor 3 matters even if the expression is already written as one function.

### Three families of curves

The number $e$ is the positive base for which the exponential's slope at zero is 1. Since $e^{x+h}=e^xe^h$, factor $e^x$ outside the difference quotient.

The remaining limit $(e^h-1)/h$ is 1. Thus $(e^x)'=e^x$.

If $y=\ln x$ then $e^y=x$. Differentiate with respect to $x$ to obtain $e^y(dy/dx)=1$. Divide by $e^y=x$ to get $1/x$ for $x>0$.

For a positive inner function $u$, the chain rule gives $(\ln u)'=u'/u$.

With angles in radians, $(\sin x)'=\cos x$ and $(\cos x)'=-\sin x$.

These follow from the angle addition formulas and the small-angle limits $\sin h/h\to1$ and $(\cos h-1)/h\to0$.

Velocity around the unit circle points along its tangent.

| Outer rule applied to $u$ | Slope with respect to $x$ |
|---|---|
| $u^n$ | $nu^{n-1}u'$ |
| $e^u$ | $e^u u'$ |
| $\ln u$ for $u>0$ | $u'/u$ |
| $\sin u$ | $(\cos u)u'$ |
| $\cos u$ | $-(\sin u)u'$ |

### Worked example · Why a squared prediction error has a factor of the input

A line predicts $\hat y=wx+b$. The observed answer is $y$. Find the sensitivity of squared error to $w$, treating $x,b,y$ as fixed.

**Step 1.** Name the intermediate value. Let $r$ be prediction minus observation.

$$
r=wx+b-y\qquad L=r^2
$$

**Step 2.** Differentiate each stage with respect to its own input.

$$
\frac{dL}{dr}=2r\qquad\frac{dr}{dw}=x
$$

**Step 3.** Multiply the sensitivities. Substitute the original expression for $r$.

$$
\frac{dL}{dw}=2rx=\boxed{2(wx+b-y)x}
$$

**Step 4.** Test the sign at $w=1,x=2,b=0,y=6$.

$$
2(2-6)(2)=-16
$$

**Check your reasoning.** The current prediction is too small. Increasing the weight a little raises the prediction and lowers the error. The negative derivative agrees. At $x=0$, changing this weight cannot affect the prediction, and the formula gives zero.

> [!question]- Practice · 3 problems to try on your own
>
> **1.** For prediction $\hat y=wx$ and loss $L=(\hat y-y)^2$, differentiate with respect to $w$ with fixed $x,y$.
>
> > [!success]- Show solution 1
> > The error changes at rate $x$ with respect to $w$.
> >
> > Squaring has slope twice the error.
> >
> > Multiply to obtain $dL/dw=2(wx-y)x$.
> >
> > This is a one-weight backward pass.
>
> **2.** Find the derivative of $\ln(1+x^2)$ and evaluate it at $x=1$.
>
> > [!success]- Show solution 2
> > The inside derivative is $2x$.
> >
> > Divide by $1+x^2$ to get $2x/(1+x^2)$.
> >
> > At 1 the value is 1.
>
> **3.** Differentiate $\cos(3t)$ and evaluate at $t=\pi/6$.
>
> > [!success]- Show solution 3
> > Multiply the outer slope by 3 to get $-3\sin(3t)$.
> >
> > At $3t=\pi/2$ the result is $-3$.

## 29 · Curvature, extrema and local approximations

The first derivative tells you how a curve is moving. To tell whether the slope itself is increasing or decreasing, differentiate once more.

Differentiate a derivative to measure how the slope changes.

$f''(x)$ is “f double prime.” A positive second derivative over an interval indicates increasing slope there.

In motion, the first derivative of position is velocity and the second is acceleration.

### What a flat tangent can and cannot tell you

At zero, $x^2$, $-x^2$ and $x^3$ all have horizontal tangents. The first is a valley, the second a peak and the third keeps rising through the flat point. Checking only the slope misses these distinctions.

For a continuous function on a closed bounded interval, check endpoints and interior points where the derivative is zero or undefined.

At a stationary point, a positive second derivative implies a strict local minimum and a negative one a strict local maximum. Zero is inconclusive.

### Worked example · Looking for the largest and smallest values

Find the extremes of $f(x)=x^2-4x+7$ on the closed interval $[0,5]$.

**Step 1.** Find candidate points inside the interval. This polynomial has a derivative everywhere.

$$
f'(x)=2x-4=0\quad\Longrightarrow\quad x=2
$$

**Step 2.** Check curvature. The second derivative is positive.

$$
f''(x)=2
$$

**Step 3.** Compare the candidate with both endpoints.

| Location | Calculation | Height |
|---|---|---:|
| Left end | $0-0+7$ | 7 |
| Stationary point | $4-8+7$ | 3 |
| Right end | $25-20+7$ | 12 |

**Check your reasoning.** The minimum is 3 at $x=2$. The maximum is 12 at $x=5$. Completing the square gives $(x-2)^2+3$, confirming the minimum.

### Approximating a nearby value

A Taylor polynomial matches a function and successive derivatives at a chosen center $a$. For small $h$, $f(a+h)\approx f(a)+hf'(a)+h^2 f''(a)/2$.

Higher powers use the corresponding derivatives divided by factorials. Accuracy depends on the function, order and distance from the center.

The constant term matches the height, the linear term matches the slope and the quadratic term matches the curvature. The factor of two in the denominator compensates for differentiating a square twice.

$$
e^{0.1}\approx1+0.1+\frac{0.1^2}{2}=1.105
$$

The actual value is about 1.10517. A good approximation near the center does not guarantee useful accuracy far away.

> [!question]- Practice · 3 problems to try on your own
>
> **1.** For $s(t)=4t^2+3t$, find velocity and acceleration at 2 seconds if position is in meters.
>
> > [!success]- Show solution 1
> > $s'(t)=8t+3$ gives 19 m/s.
> >
> > $s''(t)=8$ gives $8$ meters per second squared.
>
> **2.** Why can a search for zero derivatives miss the minimum of $|x|$ on $[-1,1]$?
>
> > [!success]- Show solution 2
> > The minimum is at the corner $x=0$, where the derivative is undefined.
> >
> > The derivative is either $-1$ or 1 elsewhere and never zero.
>
> **3.** Approximate $\ln(1.1)$ through second order around 1. Why does the quadratic term reduce the result?
>
> > [!success]- Show solution 3
> > For $\ln x$, $f(1)=0$, $f'(1)=1$ and $f''(1)=-1$.
> >
> > The estimate is $0+0.1-0.005=0.095$.
> >
> > Negative curvature puts the curve below its tangent.

## 30 · Integration as accumulated change

If a bicycle travels at 4 meters per second for 3 seconds, multiplying gives 12 meters. On a speed-versus-time graph, that product is the area of a rectangle. If speed changes continuously we can divide the trip into short intervals and add the distances.

### From rectangles to an integral

A definite integral $\int_a^b f(x)\,dx$ adds signed contributions over an interval.

For a continuous function, divide the interval into strips of width $\Delta x=(b-a)/n$, add height times width and let the largest strip width approach zero.

Negative values subtract area.

Imagine $v(t)=t$ meters per second on the interval from 0 to 2 seconds. The speed starts at zero and ends at 2. Rectangles based on the left edge underestimate every increasing portion. Rectangles based on the right edge overestimate it.

| Equal intervals | Left sum | Right sum |
|---:|---:|---:|
| 1 | 0 | 4 |
| 2 | 1 | 3 |
| 4 | 1.5 | 2.5 |
| 8 | 1.75 | 2.25 |

The exact triangle area is 2. If the graph describes signed velocity, regions below zero subtract from displacement. For total distance integrate the absolute value of velocity.

### Why differentiation undoes accumulation

For continuous $f$, the accumulation $A(x)=\int_a^x f(t)\,dt$ has derivative $f(x)$. A small added strip contributes about $f(x)\Delta x$.

Conversely, if $F'=f$, the definite integral from $a$ to $b$ is $F(b)-F(a)$.

An antiderivative $F$ satisfies $F'=f$.

The indefinite integral represents all antiderivatives on an interval, written $F(x)+C$, because every constant differentiates to zero.

A definite integral gives a number for fixed endpoints.

The letter $C$ appears because changing the initial height of a function leaves its derivative unchanged. A definite integral subtracts two heights, so the same constant cancels.

### Worked example · How far did a changing velocity carry us?

From $t=1$ to $t=3$, a moving object has velocity $v(t)=2t+1$ meters per second. Find its displacement.

**Step 1.** Write what is accumulated and over which interval.

$$
\int_1^3 (2t+1)\,dt
$$

**Step 2.** Find a function whose derivative is the integrand. Differentiating $t^2+t$ returns $2t+1$.

$$
F(t)=t^2+t
$$

**Step 3.** Evaluate at the upper end, then subtract the lower end.

$$
F(3)-F(1)=(9+3)-(1+1)=\boxed{10\ \mathrm m}
$$

**Check your reasoning.** The straight-line velocity rises from 3 to 7. Average velocity is 5 over two seconds, which gives the same 10 meters.

### Reversing the power rule

$$
\int x^n\,dx=\frac{x^{n+1}}{n+1}+C\quad(n\ne-1,\ x>0)
$$

The added power and denominator cancel under differentiation. When $n=-1$ this recipe would divide by zero. On a positive interval use $\int (1/x)\,dx=\ln x+C$ instead.

> [!question]- Practice · 3 problems to try on your own
>
> **1.** Consider $f(x)=x^2$ on $[0,1]$. Use four left rectangles on the same interval. Is the estimate high or low?
>
> > [!success]- Show solution 1
> > Width is 0.5.
> >
> > Heights are $0,0.5,1,1.5$.
> >
> > Their sum times 0.5 gives 1.5, below 2 since the function increases.
>
> **2.** Find an antiderivative of $6x^2+4x$ that is 5 at zero.
>
> > [!success]- Show solution 2
> > Integrate termwise to get $2x^3+2x^2+C$.
> >
> > At zero $C=5$.
> >
> > Differentiation recovers $6x^2+4x$.
>
> **3.** A density is $2x$ on $[0,1]$ and zero elsewhere. Verify total probability and find $P(X\le0.5)$.
>
> > [!success]- Show solution 3
> > Total area is $1^2-0^2=1$.
> >
> > The requested area is $0.5^2-0=0.25$.
> >
> > The density favors values near one.

## 31 · Choosing an integration method

Start by asking what you know. With a formula, look for a derivative rule running backward. With measurements at a few times, you may need a geometric estimate instead.

### Substitution reverses the chain rule

If one part of an expression looks like the derivative of another part, give the inside function a name. The notation $du$ then records the associated change of variable. For $u=x^2$, we write $du=2x\,dx$.

$$
\int 2x e^{x^2}\,dx=\int e^u\,du=e^{x^2}+C
$$

Differentiate the final expression to check both the exponent and the factor $2x$.

### Worked example · Changing variables and endpoints together

Evaluate the following definite integral.

$$
\int_0^2 2x(1+x^2)^2\,dx
$$

**Step 1.** Choose the inner expression and find its differential.

$$
u=1+x^2\qquad du=2x\,dx
$$

**Step 2.** Convert the endpoints. The new variable begins at 1 and ends at 5.

$$
x=0\Rightarrow u=1\qquad x=2\Rightarrow u=5
$$

**Step 3.** Apply the power rule for antiderivatives and subtract.

$$
\int_1^5 u^2\,du=\left[\frac{u^3}{3}\right]_1^5=\frac{125-1}{3}=\boxed{\frac{124}{3}}
$$

**Check your reasoning.** An independent check is to expand the original integrand to $2x+4x^3+2x^5$. Its antiderivative is $x^2+x^4+x^6/3$, giving the same result.

### Integration by parts reverses the product rule

Integrate both terms of $(uv)'=u'v+uv'$ and move one term across. The result is $\int u\,dv=uv-\int v\,du$. Choose the part to differentiate so the new integral is simpler.

For $\int xe^x dx$, take $u=x$ and $dv=e^x dx$. Then $du=dx$ and $v=e^x$. Substitution gives

$$
\int xe^x\,dx=xe^x-\int e^x\,dx=xe^x-e^x+C
$$

### When only the measurements are available

With sampled values, approximate each pair by a straight line. The trapezoid area equals width times mean endpoint height. Sum over neighboring pairs.

Curvature between samples is lost.

For $x^2$ sampled at 0, 0.5 and 1 the heights are 0, 0.25 and 1. The two trapezoids add up to $0.5(0+0.25)/2+0.5(0.25+1)/2=0.375$. The integral is actually $1/3$. The straight segments overestimate this upward-curving graph.

> [!question]- Practice · 3 problems to try on your own
>
> **1.** Compute $\int_0^1 2x(1+x^2)^3\,dx$ by substitution.
>
> > [!success]- Show solution 1
> > Set $u=1+x^2$.
> >
> > The limits become 1 and 2.
> >
> > Integrate $u^3$ to obtain $(2^4-1^4)/4=15/4$.
> >
> > Change the bounds when changing variables.
>
> **2.** A device draws 10, 14 and 12 watts at 0, 2 and 5 seconds. Estimate energy in joules.
>
> > [!success]- Show solution 2
> > For the first two seconds, $2(10+14)/2=24$.
> >
> > For the next three, $3(14+12)/2=39$.
> >
> > Total 63 joules.
> >
> > Unequal time gaps need different widths.
>
> **3.** Estimate the integral of $x^2$ from 0 to 2 using one trapezoid, then two equal-width trapezoids. Which estimate is closer?
>
> > [!success]- Show solution 3
> > With width 2 and heights 0 and 4, the estimate is $2(0+4)/2=4$.
> >
> > With widths of one and heights 0, 1 and 4, the estimate is $(0+1)/2+(1+4)/2=3$.
> >
> > The exact value is $[x^3/3]_0^2=8/3$. The second estimate is closer.

## 32 · Surfaces, partial derivatives and gradients

When one input changes, we can draw a curve. With two inputs, imagine the output as the elevation of a landscape. A **contour** joins points of equal height. A partial derivative measures the slope of one slice through the landscape.

### Reading a surface in a table

Consider $L(w,b)=(w-2)^2+b^2$. Find the row for $b$ and the column for $w$. The entries are function values.

| $b$ versus $w$ | 0 | 1 | 2 | 3 | 4 |
|---|---:|---:|---:|---:|---:|
| 2 | 8 | 5 | 4 | 5 | 8 |
| 1 | 5 | 2 | 1 | 2 | 5 |
| 0 | 4 | 1 | **0** | 1 | 4 |
| −1 | 5 | 2 | 1 | 2 | 5 |
| −2 | 8 | 5 | 4 | 5 | 8 |

Read $\partial L/\partial w$ as “the partial derivative of L with respect to w.” Vary $w$ while holding other independent inputs fixed.

Any quantity computed from $w$ still changes with it.

A gradient collects the partial derivatives in the order you name the variables. For this example, changing $w$ holds $b^2$ constant. Changing $b$ holds $(w-2)^2$ constant.

$$
\nabla L=\left[\frac{\partial L}{\partial w},\frac{\partial L}{\partial b}\right]=[2(w-2),2b]
$$

For a unit direction $u$, the local change per unit distance is $D_u f=\nabla f\cdot u$.

This is largest along a nonzero gradient and most negative opposite it because the dot product contains the cosine of the angle.

### Worked example · Deriving a best-fit straight line

Why does the least-squares line pass through the pair of sample means $(\bar x,\bar y)$?

**Step 1.** Name each prediction error and add their squares.

$$
r_i=a+bx_i-y_i\qquad L=\sum_{i=1}^{n}r_i^2
$$

**Step 2.** Differentiate with respect to the intercept $a$. Each residual changes at rate one. At an unconstrained minimum this derivative vanishes.

$$
\frac{\partial L}{\partial a}=2\sum_i r_i=0
$$

**Step 3.** Expand the sum. There are $n$ copies of the same intercept.

$$
na+b\sum_i x_i-\sum_i y_i=0
$$

**Step 4.** Divide by $n$ and rearrange.

$$
\boxed{\bar y=a+b\bar x}
$$

**Check your reasoning.** The predicted height at the mean input equals the mean observed height. If that failed, shifting the entire line upward or downward would improve the fit.

### The remaining slope calculation

The derivative with respect to $b$ gives $2\sum_i x_i r_i=0$. Since $\sum_i r_i=0$, subtracting $\bar x\sum_i r_i$ changes nothing. Substitute $a=\bar y-b\bar x$ into each residual.

$$
\sum_i(x_i-\bar x)\big[b(x_i-\bar x)-(y_i-\bar y)\big]=0
$$

Move the second term to the right and divide by the sum of squared horizontal deviations when it is nonzero. This recovers the regression slope from Part IV.

> [!question]- Practice · 3 problems to try on your own
>
> **1.** Use $L=(wx+b-y)^2$. At $x=2,y=6,w=1,b=1$, find the prediction, error, loss and both slopes.
>
> > [!success]- Show solution 1
> > Prediction is 3, error $-3$ and loss 9.
> >
> > The slopes are $2(-3)(2)=-12$ and $2(-3)=-6$.
> >
> > Compute both at the same parameter values.
>
> **2.** For $L=(w-2)^2+b^2$ compute $\nabla L$ at $(4,-1)$.
>
> > [!success]- Show solution 2
> > The gradient is $[2(w-2),2b]$, so at the point it is $[4,-2]$.
> >
> > Moving a little in the opposite direction decreases the loss.
>
> **3.** At a point the gradient is $[3,4]$. What is the rate along $[-4/5,3/5]$? Does zero guarantee a flat function for a large step?
>
> > [!success]- Show solution 3
> > The dot product is $-12/5+12/5=0$.
> >
> > Only the first-order change vanishes.
> >
> > Curvature can still change the value.

## 33 · Chain rules for many paths and outputs

In a chain, multiply sensitivities along the path. At a fork, a single input can affect the same final quantity through several routes. Add the contributions of all routes. This is the reason a shared variable has to be counted more than once.

### Tracing one input through two paths

If $z=f(u,v)$ and both $u,v$ depend on $x$, multiply sensitivities along each path and add the paths.

$dz/dx=(\partial f/\partial u)(du/dx)+(\partial f/\partial v)(dv/dx)$.

Let $u=x^2$, $v=3x$ and $z=uv$. There are two ways $x$ can affect $z$.

| Path | Local slopes | Contribution at $x=2$ |
|---|---|---:|
| Through $u$ | $2x$ then $v$ | $4(6)=24$ |
| Through $v$ | $3$ then $u$ | $3(4)=12$ |

The combined slope is 36. Expanding first gives $z=3x^3$ and $z'=9x^2$, which agrees at 2.

### Several output quantities

A vector-valued function has several output gradients.

Stack them as rows of the Jacobian $J$, where $J_{ij}=\partial f_i/\partial x_j$. A map from $n$ inputs to $m$ outputs gives shape $m\times n$.

For small changes $\Delta y\approx J\Delta x$.

For a scalar loss the Hessian is the Jacobian of its gradient. Entry $H_{ij}$ is a second partial derivative. Diagonal entries measure curvature along coordinates.

Off-diagonal entries describe how one coordinate changes another's slope.

### Worked example · Predicting a small simultaneous change

Let $f(x,y)=(x+y,xy)$. Estimate the effect of increasing both inputs by 0.1 from $(2,3)$.

**Step 1.** Place the partial derivatives of the sum in row one and those of the product in row two.

$$
J=\begin{bmatrix}1&1\\y&x\end{bmatrix}\qquad J(2,3)=\begin{bmatrix}1&1\\3&2\end{bmatrix}
$$

**Step 2.** Multiply by the change vector.

$$
\Delta f\approx\begin{bmatrix}1&1\\3&2\end{bmatrix}\begin{bmatrix}0.1\\0.1\end{bmatrix}=\begin{bmatrix}0.2\\0.5\end{bmatrix}
$$

**Step 3.** Compare with the actual product change.

$$
2.1(3.1)-2(3)=6.51-6=0.51
$$

**Check your reasoning.** The extra 0.01 is $(0.1)(0.1)$. Linear approximation neglects that second-order contribution. The sum has no such product, so its estimate is exact.

### Differentiating a matrix product

Use column vectors and $y=Wx+b$. Let $g$ be the column of loss derivatives with respect to $y$.

Since $y_i=\sum_j W_{ij}x_j+b_i$, each $W_{ij}$ influences just row $i$ by $x_j$. Thus $\nabla_W L=gx^\top$, $\nabla_b L=g$ and $\nabla_x L=W^\top g$.

Here $g$ means the sensitivities sent back from the final scalar loss. The product $gx^\top$ pairs each output sensitivity with each input feature. Its shape must match $W$, one slope for every weight. This provides a useful check on any proposed derivative.

> [!question]- Practice · 3 problems to try on your own
>
> **1.** For a residual branch $y=x+f(x)$, derive the gradient for $f(x)=x^2$ at $x=3$.
>
> > [!success]- Show solution 1
> > The direct path contributes 1 and the curved path contributes $2x=6$.
> >
> > The result is 7.
> >
> > The direct path accounts for one of those seven units.
>
> **2.** For $L=x^2-y^2$ find the Hessian and compare the two coordinate directions.
>
> > [!success]- Show solution 2
> > Rows are $[2,0]$ and $[0,-2]$.
> >
> > One direction curves up and the other down.
> >
> > The origin is a saddle even though its gradient is zero.
>
> **3.** For row batches $Y=XW$ with $X$ shaped $[8,3]$ and $W$ shaped $[3,5]$, what shapes and formulas give the two gradients from $G=\nabla_Y L$?
>
> > [!success]- Show solution 3
> > $G$ is $[8,5]$.
> >
> > $X^\top G$ gives $[3,5]$ for $W$ and $GW^\top$ gives $[8,3]$ for $X$.
> >
> > The product over the batch adds contributions from shared weights.

# Part VI · The mathematics of learning and information

## 34 · Minimizing a function one step at a time

Suppose you can measure the height and slope at your current position but cannot see the entire curve. The slope tells you which small move goes downhill. Deciding how far to move requires more care.

### Local and global information

A local minimum is at least as good as nearby points. A global minimum is at least as good as every allowed point. For convex functions any local minimum is global.

For nonconvex functions, initial conditions and the optimization path can matter.

A function on a convex domain is convex if the straight segment between any two graph points lies on or above the function.

In symbols, $f(tx+(1-t)y)\le tf(x)+(1-t)f(y)$ for $0\le t\le1$.

For twice differentiable functions in one dimension, nonnegative second derivative on the interval suffices.

If a convex function had a better point elsewhere, a sufficiently small step toward that point along the connecting segment would already improve a supposed local minimum. That contradiction explains why local minima are global in this case.

### Gradient descent

Choose a positive learning rate $\eta$ and update $\theta_{\text{new}}=\theta-\eta\nabla L(\theta)$. The minus sign moves against the local direction of increase.

The linear approximation predicts a loss change of $-\eta\|\nabla L\|_2^2$. For large steps curvature can dominate.

To see where the sign comes from, approximate the effect of a small step $\Delta w$ by $L'(w)\Delta w$. Choose $\Delta w=-\eta L'(w)$. Then the approximate change is $-\eta(L'(w))^2$, which cannot be positive when $\eta>0$.

### Worked example · Finding a safe step size for a quadratic

A prediction is $2w$ and the target is 6. Start at $w=1$. Minimize the squared error using a learning rate of 0.1.

**Step 1.** Write the loss and evaluate it before moving.

$$
L(w)=(2w-6)^2\qquad L(1)=16
$$

**Step 2.** Differentiate the outside square, then multiply by the inner slope 2.

$$
L'(w)=4(2w-6)\qquad L'(1)=-16
$$

**Step 3.** Subtract the scaled slope. Be careful with the two minus signs.

$$
w_{\text{new}}=1-0.1(-16)=2.6
$$

**Step 4.** Check the new loss on the original formula.

$$
L(2.6)=(5.2-6)^2=0.64
$$

**Check your reasoning.** At a rate of 0.25 the same first update would jump to 5, also giving loss 16. The direction was useful but the step went too far.

### Deriving the stability condition

The true minimum is at 3. Rewriting the update in terms of its distance from 3 gives

$$
w_{\text{new}}-3=(1-8\eta)(w-3)
$$

To get closer after every nonzero error, require $|1-8\eta|<1$. Solving the double inequality gives $0<\eta<0.25$. This range belongs specifically to this quadratic.

### When the answer must obey a constraint

A constraint limits allowed solutions.

Projected gradient descent takes a step and moves back to the nearest allowed point.

With a smooth equality constraint $g(x)=0$ and nonzero constraint gradient, a regular constrained optimum satisfies $\nabla f=\lambda\nabla g$.

This is the Lagrange multiplier condition.

For $x+y=1$, the closest point to the origin minimizes $x^2+y^2$. Substituting $y=1-x$ gives $2(x-1/2)^2+1/2$. The minimum is at $x=y=1/2$.

> [!question]- Practice · 3 problems to try on your own
>
> **1.** Use the endpoints $-1$ and 1 to show $f(x)=(x^2-1)^2$ is not convex.
>
> > [!success]- Show solution 1
> > Both endpoints have value zero.
> >
> > Their midpoint has value one, which exceeds the average height zero.
> >
> > A single violation disproves convexity.
>
> **2.** A training run stops changing. Give two possible explanations besides reaching the best solution.
>
> > [!success]- Show solution 2
> > The gradient could be zero at a saddle, or the step could be smaller than the precision of the stored parameter.
> >
> > Inspect gradients and actual parameter changes separately.
>
> **3.** For $0\le w\le1$, a proposed update gives $w=1.4$. Project it. Where does $(w-2)^2$ attain its constrained minimum?
>
> > [!success]- Show solution 3
> > The nearest feasible value is 1.
> >
> > The loss decreases up to 2, so over the allowed interval the minimum is at 1, where the unconstrained derivative is still $-2$.

## 35 · Noisy gradients and moving averages

A slope calculated on only a few observations may point in a different direction from the slope over the whole collection. You can respond by averaging across examples, across time, or by comparing each slope with its recent size. These choices answer different questions.

### Averages across observations

A full update averages all example gradients. Stochastic gradient descent uses sampled examples. A minibatch averages several.

Uniform sampling gives an unbiased estimate of the dataset mean gradient at the current parameters. Larger batches often reduce noise but use more memory.

If the individual slopes are $-6,2,7$, the overall mean is 1. The first two alone give $-2$. A single update may increase the full loss even when its estimate is unbiased across repeated samples.

### Averages across time

An exponentially weighted average retains part of the previous direction. One convention is $m_t=\beta m_{t-1}+(1-\beta)g_t$ and $w_t=w_{t-1}-\eta m_t$.

Unrolling gives weights proportional to $1,\beta,\beta^2,\ldots$ for successively older gradients.

The subscript $t$ labels the current update. $m_{t-1}$ is the previous average. When $\beta=0.9$, each new reading contributes 10% and the old summary contributes 90%. Repeated substitution produces a geometric sequence of decreasing historical weights.

Gradient magnitudes can differ across parameters.

A simple RMSProp-style update tracks $v_t=\rho v_{t-1}+(1-\rho)g_t^2$ separately for each weight and divides $g_t$ by $\sqrt{v_t}+\epsilon$.

A small positive $\epsilon$ helps avoid division by zero.

### Worked example · The first AdamW update

Start with weight 3, gradient 2 and both stored averages zero. Use $\beta_1=0.9$, $\beta_2=0.95$, learning rate 0.01 and decay 0.1. Ignore the tiny stabilizing constant in this nonzero example.

**Step 1.** Track the signed slope and the squared slope separately.

$$
m_1=0.9(0)+0.1(2)=0.2
$$

$$
v_1=0.95(0)+0.05(2^2)=0.2
$$

**Step 2.** Correct the initial pull toward zero. After $t$ updates the geometric weights total $1-\beta^t$. Divide each average by its own total.

$$
\hat m_1=\frac{0.2}{1-0.9}=2\qquad\hat v_1=\frac{0.2}{1-0.95}=4
$$

**Step 3.** Scale the direction by its typical magnitude.

$$
\frac{\hat m_1}{\sqrt{\hat v_1}}=\frac22=1
$$

**Step 4.** Apply decay to the original weight and subtract the scaled change.

$$
w_1=(1-0.01\times0.1)3-0.01(1)=\boxed{2.987}
$$

**Check your reasoning.** The gradient contribution reduced the weight by 0.01 and the independent decay reduced it by another 0.003. At subsequent steps the history changes the ratio.

### Reading the full rule

Adam combines estimates of direction and squared size. AdamW additionally shrinks the weight separately. In the expression below, $\lambda$ controls decay and $\epsilon>0$ keeps the denominator safe when the squared average vanishes.

$$
w_t=(1-\eta\lambda)w_{t-1}-\eta\frac{\hat m_t}{\sqrt{\hat v_t}+\epsilon}
$$

The same calculation is performed for each parameter, with a separate history for each one.

> [!question]- Practice · 3 problems to try on your own
>
> **1.** Two microbatches contain 2 and 6 valid targets, with average gradients 4 and 8. Find their combined mean.
>
> > [!success]- Show solution 1
> > Weight by valid counts to get $(2(4)+6(8))/8=7$.
> >
> > A plain mean of means would give 6.
> >
> > This matters when padding or ignoring prompt labels.
>
> **2.** Let $m_2=0.76$ and $\beta=0.9$. If the next gradient is $-4$, what is $m_3$? Which way would the weight move?
>
> > [!success]- Show solution 2
> > $m_3=0.9(0.76)-0.4=0.284$.
> >
> > The weight still decreases for a positive learning rate because past gradients outweigh the new reversal.
>
> **3.** If $v_{t-1}=4$, $\rho=0.75$ and $g_t=4$, calculate $v_t$ and the normalized gradient ignoring epsilon.
>
> > [!success]- Show solution 3
> > $0.75(4)+0.25(16)=7$.
> >
> > The normalized gradient is $4/\sqrt7\approx1.512$.
> >
> > It need not be bounded by one.

## 36 · Backpropagation as a chain of sensitivities

In a layered function, hidden quantities have no directly observed answer. To decide how much they contributed to a mistake, begin at the final loss and ask how the loss would change if each earlier quantity changed slightly.

### Three local rules are enough to begin

If an incoming sensitivity is $g$, multiply it by the local derivative to find the sensitivity passed to each parent.

| Result | To the first input | To the second input |
|---|---|---|
| $a+b$ | $g$ | $g$ |
| $ab$ | $gb$ | $ga$ |
| $a^2$ | $2ag$ | No second input |

At a shared input, add contributions. For $L=ab+a$ at $a=2,b=3$, changing $a$ affects both the product and the extra term. Its derivative is $b+1=4$. This bookkeeping is reverse differentiation.

### A hidden unit

The first stage forms a weighted sum $u=wx+b$. Then $h=\max(0,u)$ passes only positive values. This piecewise function is called ReLU. A second weight produces $\hat y=vh$. Take the loss to be half the squared error. The factor of one half cancels the 2 from the power rule.

### Worked example · One complete forward and backward pass

Take $x=2$, $y=1$, $w=1$, $b=0$ and $v=3$. Find the sensitivity of the loss to each of the three adjustable quantities.

**Step 1.** Evaluate the forward path in order.

$$
u=1(2)+0=2\qquad h=2\qquad\hat y=3(2)=6
$$

$$
L=\tfrac12(6-1)^2=12.5
$$

**Step 2.** Start backward at the loss. Its slope with respect to the prediction is the signed error.

$$
\frac{\partial L}{\partial\hat y}=\hat y-y=5
$$

**Step 3.** The prediction is a product. Each path receives five times the other factor.

$$
\frac{\partial L}{\partial v}=5h=10\qquad\frac{\partial L}{\partial h}=5v=15
$$

**Step 4.** The hidden input is positive. ReLU's slope there is one, so the sensitivity arriving at $u$ is 15. Differentiate $u=wx+b$.

$$
\frac{\partial L}{\partial w}=15x=30\qquad\frac{\partial L}{\partial b}=15
$$

**Check your reasoning.** The first weight receives a larger slope than the bias because its input was 2. All the slopes use the same original values. Updating $v$ halfway through would mix two different functions.

If $u$ were negative, this branch would be flat and would pass no gradient back. At exactly zero ReLU has a corner and its ordinary derivative does not exist.

> [!question]- Practice · 3 problems to try on your own
>
> **1.** For $z=ab+a$, find both partial derivatives at $a=4,b=-2$.
>
> > [!success]- Show solution 1
> > The product sends a slope of $b$ toward $a$. The separate addition sends another 1.
> >
> > The total for $a$ is $b+1=-2+1=-1$.
> >
> > Only the product uses $b$, so the slope for $b$ is $a=4$.
>
> **2.** In the chapter’s hidden unit set $w=-1$, $x=2$, $b=0$, $v=3$ and $y=1$. Find the output and the derivative of loss with respect to $v$.
>
> > [!success]- Show solution 2
> > The hidden input is $-2$. ReLU returns zero, so the output is $3(0)=0$.
> >
> > The prediction error is $-1$. The derivative with respect to $v$ is the error multiplied by the hidden output, $-1(0)=0$.
> >
> > The loss can be positive even when this derivative is zero.
>
> **3.** Use the exact starting values from the hidden-unit example. Take one simultaneous step with $\eta=0.01$. Recompute the loss. What would a negative $u$ do to the hidden gradient?
>
> > [!success]- Show solution 3
> > $w=0.7,b=-0.15,v=2.9$.
> >
> > The new hidden value is $1.4-0.15=1.25$.
> >
> > Prediction is 3.625 and loss is $2.625^2/2=3.4453125$.
> >
> > For negative $u$, the ReLU slope is zero and blocks that path.
> >
> > At exactly zero this derivative does not exist.

## 37 · Information, uncertainty and compression

Imagine finding one card among eight with questions that have yes-or-no answers. If each answer halves the remaining possibilities, the counts fall from eight to four to two to one. Three answers identify the card. This is why a base-two logarithm naturally measures information.

### Surprise and its average

Information from observing an event assigned probability $p$ is $-\log_2 p$ bits. Rare events bring more surprise.

For independent events, probabilities multiply and their surprises add. Using natural logarithms changes the unit to nats.

Entropy is expected surprisal under the true distribution, $H(X)=-\sum_x p(x)\log_2 p(x)$. Treat a zero-probability term as zero by its limit.

An uncertain source has larger entropy than a predictable source with the same possible outcomes.

When every choice has the same probability, uncertainty depends only on the number of choices. When some choices dominate, a short description of the common outcome can save space on average.

### Worked example · How much information does a symbol carry?

A source sends A half the time, B one quarter and C one quarter. Find its entropy and a way to represent the symbols with that average length.

**Step 1.** Calculate the surprise of each outcome separately.

$$
-\log_2(1/2)=1\qquad-\log_2(1/4)=2
$$

**Step 2.** Weight each surprise by how often it occurs.

$$
H=\tfrac12(1)+\tfrac14(2)+\tfrac14(2)=1.5\ \text{bits}
$$

**Step 3.** Give A the single digit 0, B the pair 10 and C the pair 11. No complete symbol begins another.

| Symbol | Representation | Length | Contribution to mean length |
|---|---|---:|---:|
| A | 0 | 1 | 0.5 |
| B | 10 | 2 | 0.5 |
| C | 11 | 2 | 0.5 |

**Check your reasoning.** A written symbol has a whole number of digits, yet the mean is 1.5. The string 010110 can be separated unambiguously as 0, 10, 11, 0. A fixed two-digit representation would have required eight digits instead of six.

### How knowledge changes uncertainty

$H(Y\mid X)$ averages the remaining uncertainty about $Y$ after observing $X$.

Compute the entropy inside each group, then weight it by that group's probability.

Extra information cannot increase this average in the true distribution, although some groups can be more uncertain.

The chain rule for probabilities $p(x,y)=p(x)p(y\mid x)$ becomes addition after taking negative logs. Averaging gives $H(X,Y)=H(X)+H(Y\mid X)$.

In sequence modeling this extends to a succession of conditional predictions.

$I(X;Y)=H(Y)-H(Y\mid X)$ measures the average uncertainty about $Y$ removed by observing $X$.

It is symmetric and also equals the KL divergence of the joint distribution from the product of the marginals. It can detect nonlinear dependence.

A fair bit and an exact copy together contain one bit of information. Once the first is seen, the second adds no uncertainty. Two independent fair bits contain two. A measured association between recording conditions and call categories can indicate shared information without establishing why the pattern arose.

> [!question]- Practice · 3 problems to try on your own
>
> **1.** Compare the penalty for probability 0.5 with 0.125. What if an event assigned zero probability actually occurs?
>
> > [!success]- Show solution 1
> > The penalties are one and three bits.
> >
> > As $p$ approaches zero from above, surprise grows without bound.
> >
> > Zero assigned to an observed outcome gives infinite log loss.
>
> **2.** Find the entropy of a guaranteed result and of four equally likely results.
>
> > [!success]- Show solution 2
> > The guaranteed event contributes $-\log_2 1=0$.
> >
> > Four equal choices each carry two bits, so their weighted average is two bits.
>
> **3.** If $H(X)=2$ and $H(Y\mid X)=0.75$, what is the joint entropy? If $H(Y)=1.5$, what is $H(X\mid Y)$?
>
> > [!success]- Show solution 3
> > The joint entropy is 2.75 bits.
> >
> > Reverse the order and subtract 1.5 to obtain 1.25 bits.

## 38 · Scoring uncertain predictions

A hard decision treats two correct predictions alike. A probability forecast distinguishes a cautious guess from near certainty. Log loss directly measures how much probability the forecast placed on what actually happened.

### From scores to probabilities

A **logit** is a score that can be any real number. Exponentiation makes every score positive. Dividing by the total makes the probabilities sum to one. This is softmax.

$$
q_i=\frac{e^{z_i}}{\sum_j e^{z_j}}
$$

If the true probabilities are $p_i$, averaging the surprise under the predicted probabilities $q_i$ gives cross-entropy. Here we use natural logs, so the unit is nats.

$$
H(p,q)=-\sum_i p_i\ln q_i
$$

When one correct class $c$ is observed, its target entry is one and the others are zero. Only $-\ln q_c$ remains.

### Worked example · Why the gradient equals prediction minus target

For logits $[\ln2,0,0]$, take the first class as correct. Compute the probability, loss and slope for each score.

**Step 1.** Exponentiate and normalize.

$$
[2,1,1]\quad\Longrightarrow\quad q=[0.5,0.25,0.25]
$$

**Step 2.** Calculate the loss. Expand the logarithm of the softmax ratio before differentiating.

$$
L=-\ln(0.5)=\ln2\approx0.6931
$$

$$
L=-z_c+\ln\left(\sum_j e^{z_j}\right)
$$

**Step 3.** The first term contributes $-1$ to the correct score only. For any score $z_i$, differentiating the second term divides the derivative of the sum by the sum itself.

$$
\frac{\partial}{\partial z_i}\ln\left(\sum_j e^{z_j}\right)=\frac{e^{z_i}}{\sum_j e^{z_j}}=q_i
$$

**Step 4.** Subtract the target vector.

$$
\nabla_z L=[0.5,0.25,0.25]-[1,0,0]=[-0.5,0.25,0.25]
$$

**Check your reasoning.** The components add to zero. Raising every score by the same amount leaves all probabilities unchanged. Moving opposite this gradient increases the correct score.

### Two ways to interpret the loss

Kullback–Leibler divergence $D_{\mathrm{KL}}(p\|q)=\sum_i p_i\ln(p_i/q_i)$ measures excess expected log loss compared with using $p$ itself.

Expand the log ratio to obtain $H(p,q)-H(p)$. It is nonnegative but generally asymmetric.

Exponentiating mean log loss in nats gives perplexity. For bits use two raised to mean loss.

With assigned probabilities $q_1,\ldots,q_n$, perplexity is $(\prod_i q_i)^{-1/n}$, the reciprocal geometric mean. Lower is better under matched evaluation conditions.

For correct probabilities 0.5 and 0.125, their product is $1/16$. The geometric mean is $1/4$. Its reciprocal is perplexity 4. Changing the unit being predicted changes what this figure measures.

> [!question]- Practice · 3 problems to try on your own
>
> **1.** Use logits $[\ln 2,0,0]$. If the second class is correct, find the loss and all three gradient entries. Why do they sum to zero?
>
> > [!success]- Show solution 1
> > Loss is $-\ln0.25\approx1.3863$.
> >
> > Gradient is $[0.5,-0.75,0.25]$.
> >
> > Both probability and target sum to one, so the difference sums to zero.
> >
> > Adding a constant to every logit leaves softmax unchanged.
>
> **2.** For KL divergence, what happens if $q=p$? What happens if $q_i=0$ where $p_i>0$?
>
> > [!success]- Show solution 2
> > Every positive-probability ratio becomes one and its logarithm zero.
> >
> > A zero denominator with positive target mass gives infinite divergence.
>
> **3.** Compare losses 0.7 and 0.5 nats per token on the same text with the same tokenizer. What if one tokenizer uses whole words and the other bytes?
>
> > [!success]- Show solution 3
> > Perplexities are $e^{0.7}\approx2.014$ and $e^{0.5}\approx1.649$.
> >
> > If units differ, compare total negative log likelihood divided by $\ln2$ and by original byte count, using consistent boundaries.

# Part VII · Waves, complex numbers and signals

## 39 · Complex numbers as rotations

The equation $x^2=-1$ has no real solution. Introduce a number $i$ with $i^2=-1$ and you can keep using the familiar distributive law. This extension also supplies a convenient language for rotations.

### Two coordinates, one number

A number $z=a+bi$ corresponds to the point $(a,b)$. The horizontal coordinate is the real part and the vertical coordinate is the imaginary part. Multiplication by $i$ sends $a+bi$ to $-b+ai$. That is exactly the quarter-turn rule from geometry.

Add real and imaginary parts separately. Multiply by distributing and substituting $i^2=-1$. The conjugate $\bar z=a-bi$ reflects the point across the real axis.

Since $z\bar z=a^2+b^2$, the magnitude $|z|$ is $\sqrt{a^2+b^2}$.

### Length and angle

A nonzero complex number has magnitude $r$ and an angle $\theta$, its phase. Write $z=r(\cos\theta+i\sin\theta)$.

Recover the angle with the signs of both coordinates and the reference angle, which distinguishes quadrants.

Angles differing by whole turns represent the same direction.

A point on the unit circle at angle $\theta$ has coordinates $(\cos\theta,\sin\theta)$. Euler's formula combines these coordinates.

$$
e^{i\theta}=\cos\theta+i\sin\theta
$$

One justification comes from the exponential's Taylor expansion. Substitute $i\theta$ into the series. The even powers alternate signs because $i^2=-1$. The odd powers carry an additional $i$.

$$
e^{i\theta}=\left(1-\frac{\theta^2}{2!}+\cdots\right)+i\left(\theta-\frac{\theta^3}{3!}+\cdots\right)
$$

These two convergent series are precisely cosine and sine. Multiplying two such exponentials adds their angles.

### Worked example · A rotation that also changes length

Find $(1+i)^2$ by ordinary algebra and then interpret it geometrically.

**Step 1.** Distribute and use the defining property of $i$.

$$
(1+i)^2=1+2i+i^2=2i
$$

**Step 2.** Locate $1+i$. Its magnitude is $\sqrt2$ and its angle is $\pi/4$.

$$
1+i=\sqrt2\,e^{i\pi/4}
$$

**Step 3.** Square the magnitude and double the angle.

$$
(\sqrt2)^2e^{i\pi/2}=2i
$$

**Check your reasoning.** The result is two units above the origin. The magnitude is 2 and the combined rotation is a quarter turn. The coordinate and angle calculations describe the same point.

> [!question]- Practice · 3 problems to try on your own
>
> **1.** Compute $i^3,i^4,i^{17}$ and solve $x^2=-9$.
>
> > [!success]- Show solution 1
> > $i^3=-i$, $i^4=1$ and $i^{17}=(i^4)^4i=i$.
> >
> > Both $3i$ and $-3i$ square to $-9$.
>
> **2.** Find the magnitude and squared magnitude of $3-4i$. Why is the second always real?
>
> > [!success]- Show solution 2
> > The magnitude is 5.
> >
> > Multiplying by the conjugate gives $3^2+4^2=25$.
> >
> > The two imaginary cross terms cancel.
> >
> > Spectral power calculations use this fact.
>
> **3.** Compute $2e^{i\pi/2}\times3e^{i\pi/2}$.
>
> > [!success]- Show solution 3
> > Multiply radii to get 6 and add the angles to get $\pi$.
> >
> > The product is $6e^{i\pi}=-6$.
> >
> > Direct multiplication $(2i)(3i)$ agrees.

## 40 · Sampling, phase and aliasing

A continuous wave has a value at every instant. A recording preserves measurements only at chosen times. If different waves agree at every measurement, no amount of arithmetic on those measurements alone tells you which wave produced them.

### Choosing when to measure

For sample rate $f_s$, index $n$ occurs at $t=n/f_s$. A sampled tone is $x[n]=A\sin(2\pi f n/f_s+\phi)$. Square brackets indicate a discrete index.

A recording can contain many tones at once.

Signals add sample by sample. Equal frequencies with matching phase reinforce each other. A phase difference of $\pi$ reverses the sign.

A time delay $\tau$ shifts the phase of a tone by $-2\pi f\tau$.

For a 2 Hz sine sampled eight times per second, the angle advances by $2\pi(2)/8=\pi/2$ each time.

| Index $n$ | 0 | 1 | 2 | 3 | 4 |
|---|---:|---:|---:|---:|---:|
| Time in seconds | 0 | 0.125 | 0.25 | 0.375 | 0.5 |
| Sine | 0 | 1 | 0 | −1 | 0 |
| Cosine | 1 | 0 | −1 | 0 | 1 |

### What frequencies can be distinguished?

Sampling records an analog waveform at regular instants. More samples per second allow a wider representable frequency range.

More bits per sample provide finer amplitude levels. These are different limits.

An ideal band-limited signal with highest frequency $B$ can be reconstructed from uniform samples at a rate strictly above $2B$ under the sampling theorem's assumptions.

The Nyquist frequency is $f_s/2$.

Frequencies separated by integer multiples of $f_s$ produce identical complex samples because the extra angle at integer $n$ is a whole number of turns.

For real cosines, positive and negative frequencies give the same samples.

### Worked example · Two tones that leave identical samples

A cosine at 5 kHz is sampled at 8 kHz. Show why the measurements also fit a 3 kHz cosine.

**Step 1.** Express the angle per sample in turns. Write $5/8$ as $1-3/8$.

$$
\cos(2\pi\,5n/8)=\cos(2\pi n-2\pi\,3n/8)
$$

**Step 2.** Remove $n$ complete turns. Sample indices are integers.

$$
\cos(-2\pi\,3n/8)
$$

**Step 3.** Cosine has the same value at opposite angles.

$$
\cos(2\pi\,3n/8)
$$

**Check your reasoning.** The two sequences agree at every index. The original 5 kHz frequency exceeds half the sampling rate. Filtering before reducing a sample rate prevents unwanted frequencies from being folded into the retained band.

> [!question]- Practice · 3 problems to try on your own
>
> **1.** Find the first four samples of a 2 Hz unit cosine starting at phase zero, sampled eight times per second.
>
> > [!success]- Show solution 1
> > Evaluate cosine at $0,\pi/2,\pi,3\pi/2$ to get $1,0,-1,0$.
> >
> > It has the same frequency as the sine but a different phase.
>
> **2.** How many samples represent 250 ms of mono audio at 16 kHz? What is their duration if played at 8 kHz without resampling?
>
> > [!success]- Show solution 2
> > $0.25(16000)=4000$ samples.
> >
> > Their new playback duration is $4000/8000=0.5$ seconds.
> >
> > Playback frequency also halves.
>
> **3.** A 48 kHz recording is reduced to 16 kHz without filtering. Where can a 10 kHz cosine appear?
>
> > [!success]- Show solution 3
> > Subtract 16 kHz to obtain $-6$ kHz.
> >
> > The cosine appears at 6 kHz.
> >
> > Filter out frequencies above the new 8 kHz limit with room for a transition band before downsampling.

## 41 · Convolution and filtering

A measurement may combine the event you care about with rapid fluctuations. A local average preserves a constant region and softens quick reversals. A local difference does the opposite. Both are weighted sums of neighboring values.

### Writing a local rule once

A finite linear filter combines shifted signal values using a kernel $h$. For discrete convolution, $y[n]=\sum_k h[k]x[n-k]$.

This reverses the offset of the input relative to the kernel.

Many neural-network convolution layers actually implement cross-correlation with unflipped learned kernels.

For a two-entry kernel, the sum reduces to $y[n]=h[0]x[n]+h[1]x[n-1]$. The index $n$ names the output time. The index $k$ in the general formula counts how far back to look.

### Worked example · Tracking the effect of a two-point average

Apply equal weights to the current and previous samples of $[2,4,8]$. Use zero outside the original sequence.

**Step 1.** Write the rule with the two weights.

$$
y[n]=\frac{x[n]+x[n-1]}2
$$

**Step 2.** Move the window one sample at a time. Include the final overlap with a zero.

| $n$ | Current | Previous | Average |
|---:|---:|---:|---:|
| 0 | 2 | 0 | 1 |
| 1 | 4 | 2 | 3 |
| 2 | 8 | 4 | 6 |
| 3 | 0 | 8 | 4 |

**Step 3.** Check the total after including the last overlap.

$$
1+3+6+4=14=2+4+8
$$

**Check your reasoning.** Each original entry contributes half to two neighboring outputs. Keeping only the first three would lose the final contribution. The choice at the boundaries is part of the mathematical definition.

### Frequency response

A low-pass filter keeps lower frequencies, a high-pass filter keeps higher ones and a band-pass selects a range.

For a simple finite kernel evaluate its DFT-like sum $H(\omega)=\sum_k h[k]e^{-i\omega k}$ to see how it scales a sinusoid at angular frequency $\omega$ radians per sample.

The average has response $(1+e^{-i\omega})/2$. For $\omega=0$ it gives one. For $\omega=\pi$ it gives zero. This explains why alternating $+1,-1$ samples cancel in the interior.

### Noise in a communication channel

A channel describes probabilities of observations given an input. For a binary symmetric channel a bit flips independently with probability $p$.

With a fair input, the output is fair and mutual information is $1-H_2(p)$ bits, where $H_2(p)=-p\log_2p-(1-p)\log_2(1-p)$.

If the flip probability is 1, every bit arrives reversed. Knowing the rule makes perfect recovery possible. At a flip probability of one half, either output is equally likely for either input. Predictable distortion and lost information are different problems.

> [!question]- Practice · 3 problems to try on your own
>
> **1.** Use $x=[2,4,8]$ with zero padding. Apply $h=[1,-1]$ to the same input and report the first three outputs. What happens to a constant interior segment?
>
> > [!success]- Show solution 1
> > Subtract each previous sample from the current one to get $2,2,4$.
> >
> > Equal neighbors cancel.
> >
> > Boundary conventions affect the ends.
>
> **2.** Evaluate $H(0)$ and $H(\pi)$ for the difference kernel $[1,-1]$.
>
> > [!success]- Show solution 2
> > $H(\omega)=1-e^{-i\omega}$.
> >
> > At zero the answer is 0, at $\pi$ it is 2.
> >
> > High-frequency noise can be amplified by differencing.
>
> **3.** Send one bit three times through independent flips with $p=0.1$. Find the majority-vote error probability.
>
> > [!success]- Show solution 3
> > Failure means two or three flips.
> >
> > It occurs with probability $3(0.1)^2(0.9)+(0.1)^3=0.028$.
> >
> > Reliability improved at the cost of three channel uses.
> >
> > Correlated noise changes the calculation.

## 42 · Fourier analysis and the frequency grid

A waveform can look complicated because several simple vibrations are added together. Imagine comparing it with a reference wave at one candidate frequency. Matching oscillations reinforce when multiplied and summed. Mismatched oscillations can cancel over complete cycles.

### Why projections reveal frequencies

A periodic signal can be described by sine and cosine components at multiples of a fundamental frequency $f_0=1/T$. Those multiples are harmonics.

For well-behaved periodic signals, projecting over a complete period isolates coefficients because distinct harmonics are orthogonal.

This is the same idea as a dot product. The direction here is an entire reference waveform. Sine and cosine together capture tones whose starting phases differ.

For an integrable continuous signal a common convention is $X(f)=\int_{-\infty}^{\infty}x(t)e^{-i2\pi ft}\,dt$.

Read this as comparing the whole signal with a rotating reference at frequency $f$. Magnitude indicates strength in this representation and angle gives phase.

A delay by $\tau$ replaces $x(t)$ with $x(t-\tau)$. Substituting $u=t-\tau$ in the transform separates a factor $e^{-i2\pi f\tau}$ of magnitude one. Phase can change even when the magnitudes stay the same.

### The finite version

For $N$ samples the DFT computes $X[k]=\sum_{n=0}^{N-1}x[n]e^{-i2\pi kn/N}$. Each bin compares the vector with a different sampled oscillation.

The inverse uses a positive angle and divides by $N$ under this convention. Bin spacing is $f_s/N$.

$$
X[k]=\sum_{n=0}^{N-1}x[n]e^{-i2\pi kn/N}
$$

Here $k$ counts how many full turns the reference makes in the window. A frame lasting $N/f_s$ seconds therefore places bin $k$ at $kf_s/N$ hertz, with the upper part of the grid interpreted as negative frequencies.

### Worked example · A complete four-sample transform

Compute the DFT of $[1,0,-1,0]$ by hand.

**Step 1.** Drop terms whose sample is zero. Only $n=0$ and $n=2$ contribute.

$$
X[k]=1-e^{-i2\pi k(2)/4}=1-e^{-i\pi k}
$$

**Step 2.** A half turn gives $-1$, so $k$ half turns give $(-1)^k$.

$$
X[k]=1-(-1)^k
$$

**Step 3.** Substitute the four allowed indices.

| $k$ | 0 | 1 | 2 | 3 |
|---|---:|---:|---:|---:|
| $(-1)^k$ | 1 | −1 | 1 | −1 |
| $X[k]$ | 0 | 2 | 0 | 2 |

**Check your reasoning.** The zero bin equals the sum of the input samples, which is zero. Bins 1 and 3 form the positive and negative frequency pair of the real cosine.

### Why an FFT gives the same result

An FFT is an efficient algorithm for the same DFT. In radix two, separate even and odd input indices. Compute their half-length transforms $E$ and $O$.

Here $W$ denotes a single clockwise rotation by one $N$th of a turn. Multiplying by $W^k$ compensates for the one-sample offset of the odd group.

For $k<N/2$ combine $X[k]=E[k]+W^k O[k]$ and $X[k+N/2]=E[k]-W^k O[k]$, where $W=e^{-i2\pi/N}$.

For these four samples the even-indexed sequence is $[1,-1]$ and the odd sequence is $[0,0]$. Their two-point transforms are $[0,2]$ and $[0,0]$. The two combination rules therefore return the same pair twice. The FFT changes how the sum is organized while preserving the transform.

> [!question]- Practice · 3 problems to try on your own
>
> **1.** Does a pure delay change transform magnitude? Can a magnitude-only feature always recover timing?
>
> > [!success]- Show solution 1
> > The multiplier has magnitude one, so magnitude is unchanged.
> >
> > Different delays can have identical magnitudes.
> >
> > A time-localized representation helps preserve when events occur.
>
> **2.** At $f_s=8000$ and $N=400$, find bin spacing and the index of a 1 kHz tone aligned to the grid.
>
> > [!success]- Show solution 2
> > Spacing is $8000/400=20$ Hz.
> >
> > The positive-frequency bin is $1000/20=50$.
> >
> > For real input the conjugate partner is at $400-50=350$.
>
> **3.** For $N=1024$ compare the growth terms $N^2$ and $N\log_2N$. Is their ratio a guaranteed speedup?
>
> > [!success]- Show solution 3
> > They are 1,048,576 and 10,240.
> >
> > The ratio is 102.4.
> >
> > Growth terms omit constant factors and lower-order terms. Their ratio alone cannot predict exact time.

## 43 · Time, frequency and resolution

Two recordings might contain the same tones in different orders. Looking at one magnitude spectrum can hide that difference. Instead, measure the frequency content in a short window, shift the window and repeat.

### The short-time Fourier transform

An STFT computes a DFT for each short, often overlapping frame. Multiply by a window to taper edges and reduce leakage from abrupt boundaries.

A Hann window uses $0.5-0.5\cos(2\pi n/(N-1))$ for $N>1$. Hop length $H$ is the number of samples between frame starts.

A longer window gives finer spacing between frequencies but mixes events from a longer time. A smaller hop places the measurements closer together in time. These are different adjustments.

With $S$ samples and a window of $N$ samples, the last valid starting index is $S-N$ if we count from zero. Each hop advances by $H$ samples. Count the initial frame plus the number of full hops that still fit, for $S\ge N$.

$$
\text{complete frames}=1+\left\lfloor\frac{S-N}{H}\right\rfloor
$$

The floor brackets mean round down. For $S=1000$, $N=400$ and $H=200$, the starts are 0, 200, 400 and 600.

A power spectrogram stores $|X_m[k]|^2$ at frame $m$ and frequency bin $k$. To express a power ratio in decibels use $10\log_{10}(P/P_{\rm ref})$.

For amplitude ratios at matched conditions use $20\log_{10}(A/A_{\rm ref})$ since power scales with squared amplitude. Use a positive floor before taking a logarithm.

### Worked example · Reading a spectrogram as evidence

Three frequency bands were measured relative to the same reference. Describe the dominant frequency over time and compare the first and final peak powers.

| Frequency | 0 ms | 10 ms | 20 ms | 30 ms |
|---|---:|---:|---:|---:|
| 3 kHz | −50 | −50 | −35 | **−4** |
| 2 kHz | −42 | −21 | **−5** | −27 |
| 1 kHz | **−6** | **−4** | −32 | −42 |

**Step 1.** Find the largest value in each column. Among negative numbers the one closest to zero is largest.

$$
1,\ 1,\ 2,\ 3\ \mathrm{kHz}
$$

**Step 2.** Subtract the initial peak level from the final peak level.

$$
\Delta L=-4-(-6)=2\ \mathrm{dB}
$$

**Step 3.** Undo the base-ten logarithm in the power definition.

$$
\frac{P_{\text{final}}}{P_{\text{first}}}=10^{2/10}\approx1.58
$$

**Check your reasoning.** The strongest displayed band rises and its final power is about 1.58 times its initial power. These measurements alone do not establish a species, a behavior or a meaning.

### Looking at more than one time scale

Wavelets compare a signal with shifted and stretched copies of a short pattern. The Haar transform is a useful first example.

Replace a pair $(a,b)$ by an average-like coefficient $(a+b)/\sqrt2$ and a detail coefficient $(a-b)/\sqrt2$.

Recursively transform the averages to inspect longer scales.

For $[4,4,2,0]$, the first pair gives average-like value $4\sqrt2$ and detail zero. The second gives $\sqrt2$ for both. The details identify where a local change occurred. Averaging those averages examines longer patterns.

For the frame-count practice below, an even-length real DFT has $N/2+1$ distinct nonnegative bins, including zero and the Nyquist bin. This follows from the pairing of positive and negative frequencies.

> [!question]- Practice · 3 problems to try on your own
>
> **1.** Use a 16 kHz rate, 400-sample frames and a 160-sample hop without padding. How many complete frames and distinct nonnegative-frequency bins come from one second with those settings and a 400-point DFT?
>
> > [!success]- Show solution 1
> > $1+\lfloor15600/160\rfloor=98$ frames.
> >
> > A real even-length DFT has $400/2+1=201$ nonnegative bins including DC and the Nyquist bin.
>
> **2.** One bin has power 0.01 relative to a reference of 1. What value should be plotted? What does normalizing every clip by its own peak remove?
>
> > [!success]- Show solution 2
> > $10\log_{10}0.01=-20$ dB.
> >
> > Per-clip normalization retains ratios within a clip but discards differences in overall peak level between clips.
>
> **3.** For the Haar transform, reconstruct a pair from its average-like value $c=\sqrt2$ and detail $d=\sqrt2$. Check energy.
>
> > [!success]- Show solution 3
> > Use $a=(c+d)/\sqrt2=2$ and $b=(c-d)/\sqrt2=0$.
> >
> > Input squared energy is 4.
> >
> > Coefficient energy is $2+2=4$.

# Part VIII · Advanced mathematical reasoning

## 44 · Proof, recurrence and dependency

A calculation shows what happened for particular inputs. A proof explains why something must happen under stated assumptions. The first step is to separate **what is given** from **what has to follow**.

### What would make the claim false?

A statement can be true or false. “And” requires both conditions. Inclusive “or” requires at least one. Negation reverses truth.

An implication $A\Rightarrow B$ rules out the case where $A$ holds and $B$ fails. Its reverse needs separate justification.

The statement “every multiple of four is even” follows by writing $4n=2(2n)$. Its reverse fails because six is even but is not a multiple of four. One counterexample is enough to overturn a universal claim.

A direct proof starts from assumptions and uses valid steps to reach a claim.

A contrapositive proves “if B is false then A is false” for a claim $A\Rightarrow B$. Induction proves a base case and a step from one integer to the next.

A counterexample disproves a universal claim.

A **recurrence** gives each new value using earlier ones. Without a starting value, the rule $a_{n+1}=a_n+2$ could generate many sequences. With $a_0=5$, every subsequent term is determined.

### Worked example · Proving an identity for all positive whole numbers

Prove that the first $n$ positive integers sum to $n(n+1)/2$.

**Step 1.** Check the starting case.

$$
1=\frac{1(1+1)}2
$$

**Step 2.** Assume the formula works at one arbitrary positive integer $k$. Add the next term to both sides.

$$
1+\cdots+k+(k+1)=\frac{k(k+1)}2+(k+1)
$$

**Step 3.** Factor out the shared $k+1$.

$$
\frac{(k+1)(k+2)}2
$$

**Check your reasoning.** This is exactly the proposed formula with $n=k+1$. The starting case and the implication from each case to the next establish every positive integer case.

### Graphs as relationships

A graph here means a network of connections. A graph contains vertices and edges. Directed edges have orientation. A directed acyclic graph has no directed cycle.

A topological ordering lists every prerequisite before its dependents.

A computation graph supports a forward traversal and then reverse differentiation.

For $u=ab$, $v=u+c$ and $L=uv$, you need $u$ before $v$, then both before $L$. The input $u$ reaches the answer twice. That explains the two contributions when you differentiate backward.

### Reasoning about growth

Big O describes an asymptotic upper growth bound. Constants and lower-order terms still matter at practical sizes. Count work and memory separately.

For a dense $T$ by $T$ score matrix both the number of entries and the number of pair comparisons grow quadratically with sequence length.

Doubling the side of a square table multiplies the number of entries by four. Doubling a list only doubles its entries. A proportionality statement about growth does not determine the exact cost at a particular size.

> [!question]- Practice · 3 problems to try on your own
>
> **1.** Negate “every square is blue.” If every blue tile is smooth, must every smooth tile be blue?
>
> > [!success]- Show solution 1
> > A counterexample to the first statement is one square that is not blue. The negation is “at least one square is not blue.”
> >
> > No. A smooth red tile could exist while every blue tile is smooth. The reverse implication needs its own evidence.
>
> **2.** Prove that the sum of two odd integers is even. Disprove “a larger model always has smaller test error” as a logical necessity.
>
> > [!success]- Show solution 2
> > Write the integers as $2a+1,2b+1$.
> >
> > Their sum is $2(a+b+1)$.
> >
> > For the second claim, a larger model can copy a smaller model's predictions using inactive extra units.
> >
> > Identical errors already contradict strict improvement.
>
> **3.** Let $a_0=1$ and $a_{n+1}=a_n+2n+3$. Prove that $a_n=(n+1)^2$ for every integer $n\ge 0$.
>
> > [!success]- Show solution 3
> > Base case. The formula predicts $(0+1)^2=1$, which matches the starting value.
> >
> > Inductive step. Assume $a_k=(k+1)^2$ for some integer $k\ge 0$. The recurrence gives $a_{k+1}=(k+1)^2+2k+3$.
> >
> > Expand and regroup to get $k^2+4k+4=(k+2)^2$. This is the formula at index $k+1$.
> >
> > The base case and the step together prove the claim by induction.

## 45 · Approximation, sensitivity and stable formulas

A small error can enter in two different ways. The original measurement might be uncertain. Or you might know the input very precisely and lose accuracy while calculating. It helps to decide which problem you have before trying to fix it.

### Why a terminating decimal may repeat in another base

In base ten successive fractional places are tenths and hundredths. In base two they are halves, quarters and eighths. For example,

$$
0.101_2=\frac12+\frac18=\frac58=0.625
$$

An exact finite binary fraction reduces to a denominator that is a power of two. Since $1/10$ still has a factor of five downstairs, writing it in binary requires repeating digits.

### Combining absolute and relative accuracy

A fixed tolerance can be too strict for huge quantities or too generous for tiny ones. A useful criterion for finite values combines a fixed allowance near zero with an allowance proportional to the larger magnitude.

$$
|a-b|\le a_{\rm tol}+r_{\rm tol}\max(|a|,|b|)
$$

The two tolerances are often called absolute tolerance (atol) and relative tolerance (rtol). They should reflect the purpose and units of a measurement.

### How much does a perturbation matter?

Conditioning measures how sensitive the mathematical answer is to input changes. Stability concerns how an algorithm handles rounding.

For an invertible matrix, the two-norm condition number is the largest singular value divided by the smallest. Large ratios warn about sensitive directions.

For a diagonal map with factors 1 and 0.001, recovering the second input means dividing by 0.001. An error of 0.0001 in that observation becomes 0.1 in the recovered input. Extra digits in later calculations cannot recover information already lost.

### Worked example · Evaluating a sum of enormous exponentials

Find a manageable expression for $\ln(e^{1000}+e^{999})$ without writing out either exponential.

**Step 1.** Factor the larger exponential out of the sum.

$$
e^{1000}+e^{999}=e^{1000}(1+e^{-1})
$$

**Step 2.** Use the product rule for logarithms.

$$
\ln(e^{1000})+\ln(1+e^{-1})
$$

**Step 3.** Evaluate the smaller remaining terms.

$$
1000+\ln(1+0.367879\ldots)\approx\boxed{1000.31326}
$$

**Check your reasoning.** The result must exceed 1000 but cannot exceed $1000+\ln2$ because the two terms together are less than twice the larger. The estimate fits those bounds.

> [!question]- Practice · 3 problems to try on your own
>
> **1.** With absolute tolerance $10^{-8}$, relative tolerance $10^{-5}$ and values 100 and 100.0005, does this test pass?
>
> > [!success]- Show solution 1
> > The difference is 0.0005.
> >
> > The allowed error is just above 0.001, so yes.
> >
> > Choose tolerances according to units, precision and expected error.
>
> **2.** Take logits 1000 and 999. Calculate softmax probabilities for these logits without constructing either huge exponential.
>
> > [!success]- Show solution 2
> > Use $[1,e^{-1}]$ divided by $1+e^{-1}$, giving approximately $[0.73106,0.26894]$.
> >
> > If every entry is masked to negative infinity, handle that case separately.
>
> **3.** For diagonal entries 10 and 2, find the condition number. What happens if the second entry reaches zero?
>
> > [!success]- Show solution 3
> > The ratio is $10/2=5$.
> >
> > At zero an input direction is lost.
> >
> > The matrix is singular.
> >
> > In practice use a suitable solver with pivoting, QR or SVD and inspect the residual and sensitivity.

## 46 · Differential equations and time steps

Earlier, the unknown might have been a number such as a slope. A differential equation asks for a **whole function** that changes according to a rule. The rate of change can itself depend on the current value.

A differential equation relates an unknown function to its derivatives. An initial condition selects a particular solution.

The rule $dy/dt=-ky$ for constant $k>0$ says a larger current value decays faster in absolute units.

### Checking an exact solution

Start with $y(0)=y_0$. The exponential $y(t)=y_0e^{-kt}$ starts at $y_0$ because $e^0=1$. Applying the chain rule gives

$$
y'(t)=-ky_0e^{-kt}=-ky(t)
$$

Both the initial value and the rate law hold. A formula that fits only the rate law may still start at the wrong height.

### Following local slopes when a formula is unavailable

Euler's method approximates a curve by a short tangent step. For $y'=f(t,y)$, choose time step $h$ and set $y_{n+1}=y_n+h f(t_n,y_n)$.

Re-evaluate the slope after each move. This resembles gradient descent applied to continuous downhill motion.

### Worked example · Estimating decay with two tangent steps

Approximate $y(1)$ for $y'=-y$ with $y(0)=1$, using steps of length 0.5.

**Step 1.** Substitute the rate law into the step rule. The next height is the old height plus step times local slope.

$$
y_{n+1}=y_n+0.5(-y_n)=0.5y_n
$$

**Step 2.** Take the first step, then update the slope before taking the second.

$$
y_1=0.5(1)=0.5\qquad y_2=0.5(0.5)=0.25
$$

**Step 3.** Compare against the exact value.

$$
y(1)=e^{-1}\approx0.36788
$$

**Check your reasoning.** The estimate is low. The true slope becomes less negative during each interval, while our straight step keeps using the steeper starting slope.

### An alternative way to estimate an average

Monte Carlo methods approximate expectations by averaging random draws.

For independent samples with finite variance, standard error falls as $1/\sqrt n$.

The method is useful when direct integration would require too many grid points.

For $U$ uniformly distributed from zero to one, the expected square is $\int_0^1u^2\,du=1/3$. You can estimate the same quantity by averaging squares of independent draws. Smaller time steps control one kind of approximation error. More independent draws control another.

> [!question]- Practice · 3 problems to try on your own
>
> **1.** With $y_0=8$ and $k=\ln2$ per second, find the value after three seconds.
>
> > [!success]- Show solution 1
> > $8e^{-3\ln2}=8(2^{-3})=1$.
> >
> > Each second halves the value.
> >
> > The time unit must match the rate.
>
> **2.** Use $y'=-y$, $y(0)=1$ and Euler steps. Repeat with $h=0.25$ to time one. What happens with $h=3$?
>
> > [!success]- Show solution 2
> > Four steps multiply by $0.75^4\approx0.3164$, closer to the exact value.
> >
> > At $h=3$ the multiplier is $-2$, so the numerical solution oscillates and grows even though the true solution decays.
>
> **3.** An estimate based on 2,500 independent samples has standard error 0.02. About how many samples target 0.005 under the same conditions?
>
> > [!success]- Show solution 3
> > Reduce the error by factor four, so multiply the sample count by sixteen.
> >
> > $2500(16)=40000$.
> >
> > Random variation means a single larger run need not be closer every time.

## 47 · Random processes and changing states

A random variable describes a single uncertain quantity. A **stochastic process** follows a family of related quantities through time. The dependence between neighboring observations becomes part of the model.

### How uncertainty accumulates

A simple symmetric random walk starts at zero and adds either 1 or $-1$ at each step, independently and with equal probability. Each step has mean zero and variance one. After $n$ steps the mean is still zero, but the variance has grown to $n$. Its standard deviation is $\sqrt n$.

### A model with two states

A first-order Markov model assumes that given the current state, older states add no information for the next one.

Each row of its transition matrix contains probabilities for the next state. Row distributions advance by multiplication on the right.

Consider an abstract recording labeled quiet or active at each time. The row is the current state and the column is the next state. Each row sums to one.

| Current state | Next quiet | Next active |
|---|---:|---:|
| Quiet | 0.9 | 0.1 |
| Active | 0.4 | 0.6 |

### Worked example · Calculating a probability two steps ahead

Starting quiet, find the chance of being active after two steps.

**Step 1.** The first possible route stays quiet, then turns active.

$$
P(Q\to Q\to A)=0.9(0.1)=0.09
$$

**Step 2.** The second route turns active, then stays active.

$$
P(Q\to A\to A)=0.1(0.6)=0.06
$$

**Step 3.** The routes have different intermediate states and cannot both happen on one path. Add their probabilities.

$$
P(\text{active after two steps})=0.09+0.06=0.15
$$

**Check your reasoning.** The remaining probability is 0.85. A stationary distribution would give the same proportions before and after a transition. Finding one is a separate equation.

### When a choice changes the next state

An agent observes a state, chooses an action under a policy, receives a reward and enters another state.

A discounted return $G_t=\sum_{k=0}^{\infty}\gamma^k r_{t+k+1}$ values later rewards less for $0\le\gamma<1$. A state's value is its expected return under a policy.

If the first reward is 2, the second is 4 and the process then ends, the return at discount 0.5 is $2+0.5(4)=4$. Splitting the first term from the sum gives $G_t=r_{t+1}+\gamma G_{t+1}$. This connects sequential decision-making with the geometric series in Part I.

> [!question]- Practice · 3 problems to try on your own
>
> **1.** Use a symmetric walk starting at zero, with independent steps of size one. After 100 steps find the standard deviation. Can the walk end at position 3?
>
> > [!success]- Show solution 1
> > The standard deviation is 10.
> >
> > Every step changes parity.
> >
> > An even number of steps from zero must end at an even number, so 3 is impossible.
>
> **2.** Use the quiet and active transition table in this chapter. Find a stationary active fraction $a$ that remains unchanged after one step.
>
> > [!success]- Show solution 2
> > Solve $a=0.1(1-a)+0.6a=0.1+0.5a$, giving $a=0.2$.
> >
> > A stable distribution describes long-run proportions under appropriate conditions.
> >
> > It does not prove the real recordings follow this model.
>
> **3.** Choose between 3 immediately or 5 one step later, with no other rewards. Compare $\gamma=0.5$ and 0.9.
>
> > [!success]- Show solution 3
> > At 0.5 the delayed reward is worth 2.5, so choose 3.
> >
> > At 0.9 it is worth 4.5, so wait.
> >
> > Reward definition and discounting shape learned behavior.

## 48 · Estimating an unknown probability

Suppose you observed eight successes in ten trials. The ratio $8/10$ is a natural first guess for the chance of success. Three different questions arise. Which chance best explains the data? Which is most plausible after including prior knowledge? What is the average chance across the resulting uncertainty?

### Likelihood holds the data fixed

Likelihood treats the observations as fixed and asks how well different parameter values explain them.

For independent Bernoulli trials the log likelihood is $\ell(p)=s\ln p+f\ln(1-p)$. Maximizing it is equivalent to minimizing negative log likelihood.

### Worked example · Why the observed proportion maximizes likelihood

For eight successes and two failures in independent trials with a shared probability $p$, find the probability value that maximizes the likelihood.

**Step 1.** Multiply the probabilities of the observations. Counting possible orders of the trials would contribute a fixed factor that does not change the maximizer.

$$
L(p)=p^8(1-p)^2
$$

**Step 2.** Apply the increasing natural logarithm and differentiate for $0<p<1$.

$$
\ell(p)=8\ln p+2\ln(1-p)\qquad\ell'(p)=\frac8p-\frac2{1-p}
$$

**Step 3.** Set the slope to zero and clear the denominators.

$$
8(1-p)=2p\quad\Longrightarrow\quad8=10p\quad\Longrightarrow\quad p=0.8
$$

**Check your reasoning.** The second derivative is $-8/p^2-2/(1-p)^2$, negative throughout the interior. Both endpoints give likelihood zero. This stationary point is the maximum.

### Updating a distribution over possible parameters

Bayesian inference updates uncertainty about a parameter. The posterior density is proportional to likelihood times prior density.

For a Bernoulli success probability $p$, a Beta prior with positive parameters $a,b$ is proportional to $p^{a-1}(1-p)^{b-1}$.

Multiplying by $p^s(1-p)^f$ for $s$ successes and $f$ failures adds the counts to those exponents.

The Beta distribution lives between zero and one. Its two positive shape parameters describe how much density sits near different values. For a $\mathrm{Beta}(a,b)$ distribution, the mean is $a/(a+b)$. If both parameters exceed one, the peak is at $(a-1)/(a+b-2)$. The latter follows from the same derivative calculation as above.

A MAP estimate chooses the most probable discrete parameter or a point of highest posterior density in the chosen continuous parameterization.

In logs, maximize log likelihood plus log prior.

A zero-mean Gaussian prior contributes a negative multiple of squared weight size, connecting MAP to quadratic regularization.

With a $\mathrm{Beta}(2,2)$ prior and our eight successes and two failures, the posterior is $\mathrm{Beta}(10,4)$. Compare the answers.

| Question | Calculation | Estimate |
|---|---|---:|
| Maximum likelihood (MLE) | $8/10$ | 0.800 |
| Maximum posterior density (MAP) | $9/12$ | 0.750 |
| Posterior mean | $10/14$ | 0.714 |

The estimates disagree because their definitions differ. A uniform $\mathrm{Beta}(1,1)$ prior on the same observations would instead give $\mathrm{Beta}(9,3)$ with mean 0.75.

> [!question]- Practice · 3 problems to try on your own
>
> **1.** Begin with a $\mathrm{Beta}(9,3)$ posterior. Observe four more successes. Update the posterior and mean without recounting the earlier trials.
>
> > [!success]- Show solution 1
> > Start at $\mathrm{Beta}(9,3)$ and add four to the first parameter.
> >
> > $\mathrm{Beta}(13,3)$ has mean $13/16=0.8125$.
> >
> > Treating these as independent trials with a common probability is part of the model.
>
> **2.** For 8 successes in 10, find the maximum likelihood estimate. What if every trial succeeds?
>
> > [!success]- Show solution 2
> > The first estimate is 0.8.
> >
> > With all successes the likelihood increases to the boundary $p=1$.
> >
> > The zero-derivative argument for an interior solution no longer applies.
>
> **3.** Use a $\mathrm{Beta}(2,2)$ prior and 8 successes in 10 trials. Why do the MLE, MAP and posterior mean differ here?
>
> > [!success]- Show solution 3
> > The likelihood alone peaks at 0.8.
> >
> > The prior favors central values, moving the posterior peak to 0.75.
> >
> > The mean averages across the entire posterior shape, so it need not be the peak.

## 49 · Patterns, prediction and generative models

A model that generates examples needs a way to describe which outcomes are likely. For a sequence, one approach is to multiply conditional probabilities. For continuous measurements, another is to study how noise changes the distribution and learn to reverse that change.

### Generating one symbol at a time

A generative model describes a distribution from which new examples can be drawn.

An autoregressive model factors a sequence into conditional probabilities, $p(x_1,\ldots,x_T)=\prod_{t=1}^T p(x_t\mid x_{<t})$.

Another approach samples hidden variables and maps them into observations.

For a three-symbol sequence with conditional probabilities 0.5, 0.8 and 0.25, the chance of the complete sequence is $0.5(0.8)(0.25)=0.10$. The corresponding negative log likelihood is $-\ln(0.10)\approx2.303$ nats.

### Why many small comparisons can grow large

If a score is a dot product of two long vectors, it is a sum of many products. To understand its scale, assume the products are independent, and within each pair the factors are independent, centered and have variance one.

For one product, the mean is zero and the second moment is $\mathbb E[q_i^2]\mathbb E[k_i^2]=1$. Adding $d$ such terms gives variance $d$ and standard deviation $\sqrt d$. Dividing by $\sqrt d$ restores unit variance. In real data the independence assumptions may hold only approximately.

### Worked example · Mixing a clean measurement with noise

A noisy observation is defined by the formula below. The bar over $\alpha$ is part of the name of a given coefficient. Here $\bar\alpha=0.64$, the clean value is $x_0=2$ and the noise realization is $\epsilon=-1$. Find the observation and recover the clean value assuming the noise is known.

$$
x_t=\sqrt{\bar\alpha}\,x_0+\sqrt{1-\bar\alpha}\,\epsilon
$$

**Step 1.** Find both multipliers.

$$
\sqrt{0.64}=0.8\qquad\sqrt{1-0.64}=0.6
$$

**Step 2.** Combine the terms.

$$
x_t=0.8(2)+0.6(-1)=1
$$

**Step 3.** Rearrange for the clean value.

$$
x_0=\frac{x_t-0.6\epsilon}{0.8}=\frac{1+0.6}{0.8}=2
$$

**Check your reasoning.** The last calculation assumed the noise was known. Observing only the mixture usually leaves infinitely many possible pairs of signal and noise. Estimating the noise from examples is the hard part.

In one common diffusion formulation the strength of the noise changes over many steps. The predictor is given the noisy observation and the step index. Its training objective can be the mean squared difference between the added noise and the predicted noise. Generating a new example additionally requires a schedule and a reverse sampling rule.

> [!question]- Practice · 3 problems to try on your own
>
> **1.** At the first step A has probability 0.6 and B has 0.4. The best second choice after A has probability 0.5, after B it has 0.95. Does greedy selection find the best two-symbol sequence?
>
> > [!success]- Show solution 1
> > Greedy starts with A and reaches $0.6(0.5)=0.30$.
> >
> > Starting with B allows $0.4(0.95)=0.38$.
> >
> > The locally best next choice can miss the most probable complete sequence.
>
> **2.** Use signal and noise multipliers 0.8 and 0.6. If both independent components have variance one, why are square roots used? What is the variance of their mixture?
>
> > [!success]- Show solution 2
> > Variance scales by the square of each multiplier and independent variances add.
> >
> > $0.8^2+0.6^2=1$.
> >
> > Generation also requires a reverse sampling rule and a schedule.
> >
> > A denoising loss alone does not specify that sampler.
>
> **3.** Assume independent products of variance one. At $d=64$, what is the unscaled standard deviation? Which step becomes unjustified if the products are correlated?
>
> > [!success]- Show solution 3
> > The standard deviation is $\sqrt{64}=8$ under the assumptions.
> >
> > With correlated terms, the variance of a sum includes twice the sum of pairwise covariances.
> >
> > Simply adding 64 unit variances can be wrong.
> >
> > The argument is an initialization rationale rather than a universal law.

## 50 · Reading an unfamiliar mathematical argument

By now you have several ways to approach an equation even when you do not recognize its name. Begin with what comes in and what comes out. Reduce it to a small case. Then test a boundary case where you know the answer in advance.

### Read in layers

On a first pass find the research question, input, output, comparison and evidence. On a second pass create a symbol list with shapes and units.

On a third, reproduce the smallest calculation. Separate what authors measured from what they hypothesize.

When reading an empirical claim, identify the population behind it. A statement about three recording days and a statement about an entire species are very different in scope.

### Worked example · Reading an attention formula with a pencil

Interpret the expression below. Suppose $Q$ and $K$ each have three rows of four features, and $V$ has three rows of two features. Take $d=4$. Softmax acts on each row separately.

$$
A=\operatorname{softmax}\left(\frac{QK^\top}{\sqrt d}\right)V
$$

**Step 1.** Trace the shapes. A query is one row asking which keys match it. Each key is a row used for comparison.

$$
[3,4]\,[4,3]\ \longrightarrow\ [3,3]
$$

**Step 2.** The divisor is 2. For one query, suppose the three scaled scores happen to be $[0,\ln2,0]$. Convert them to probabilities.

$$
\frac{[1,2,1]}{1+2+1}=[0.25,0.5,0.25]
$$

**Step 3.** The rows of $V$ supply what is mixed. Take the values $[2,0]$, $[0,4]$ and $[2,2]$. Calculate the two features separately.

$$
\begin{aligned}a_1&=0.25(2)+0.5(0)+0.25(2)=1\\a_2&=0.25(0)+0.5(4)+0.25(2)=2.5\end{aligned}
$$

**Step 4.** The same operation returns one two-feature answer for each of the three query rows.

$$
[3,3]\,[3,2]\ \longrightarrow\ [3,2]
$$

**Check your reasoning.** Each output coordinate is a weighted average. The first lies between 0 and 2 and the second between 0 and 4. A result outside those intervals would tell you to inspect the arithmetic.

A **causal mask** restricts a row to positions up to and including its own position. Normalize the weights only over those positions. With identical allowed scores, each allowed position receives the same weight.

### From a formula to a scientific claim

Turn “make the model better” into a measurable claim.

Define the population, a baseline, a metric, an intervention, what you will hold fixed and a result that would change your mind.

Record the observations and assumptions needed to reproduce the calculation.

For example, compare two call detectors on the same held-out days at the same limit on alerts per hour. Report results per day and examine where each detector fails. A mathematical explanation of the scoring rule alone cannot establish that the detector works in another location.

When you can explain the symbols, reconstruct a small example, and identify an observation that could contradict your claim, you have a practical way to approach the next unfamiliar equation.

> [!question]- Practice · 3 problems to try on your own
>
> **1.** Use the attention expression in the chapter. What would each output row be with zero query vectors, no bias and no mask? What changes with a causal mask?
>
> > [!success]- Show solution 1
> > All scores are zero.
> >
> > Equal probabilities give each output the mean of the three value rows.
> >
> > With a causal mask each row averages only the visible prefix, so the first returns the first value.
> >
> > This gives a case you can check by hand.
>
> **2.** Across three held-out days, recall differences are $+0.12,-0.04,+0.01$. Report a summary and decide what you can responsibly claim.
>
> > [!success]- Show solution 2
> > Their equally weighted mean is $(0.12-0.04+0.01)/3=0.03$, a gain of three percentage points.
> >
> > One day worsened.
> >
> > Report each day, counts, review load and the small sample.
> >
> > Results motivate more independent tests.
> >
> > They do not establish general improvement or explain the animals' behavior.
>
> **3.** A new model used a larger sample and a different threshold. How could you isolate the effect of the new mathematical rule?
>
> > [!success]- Show solution 3
> > Use matched observations, the same split and the same method for choosing thresholds.
> >
> > Change the rule alone and repeat across independent samples.
> >
> > Separately test data and threshold changes.
> >
> > Report any interactions you investigate.

# Reference · Reading the symbols

A symbol's meaning comes from its definition in the current problem. The same letter can name a scalar in one paper and an entire matrix in another. Write down type, units and shape beside unfamiliar notation.

| Symbol | Say it aloud | Meaning |
|---|---|---|
| $a=b$, $a\ne b$ | equals, does not equal | Exact comparison |
| $a\approx b$ | approximately equals | Close under a stated tolerance |
| $a\propto b$ | a is proportional to b | $a=kb$ with constant $k$ in the comparison |
| $<,>,\le,\ge$ | less, greater, at most, at least | Order comparisons |
| $\pm$ | plus or minus | Two signs or an uncertainty margin |
| $\infty$ | infinity | Unbounded behavior, not an ordinary real number |
| $\sqrt{x}$ | square root of x | Nonnegative real root when $x\ge0$ |
| $\lfloor x\rfloor,\lceil x\rceil$ | floor, ceiling | Nearest integer downward or upward |
| $\lvert x\rvert$ | absolute value | Magnitude of a scalar |
| $\mathbb N,\mathbb Z,\mathbb Q,\mathbb R,\mathbb C$ | naturals, integers, rationals, reals, complex numbers | Number families. Whether zero is natural depends on convention |
| $x\in A$ | x belongs to A | Set membership |
| $\forall,\exists$ | for every, there exists | Quantifiers |
| $\Rightarrow,\iff$ | implies, if and only if | One-way or two-way logical relation |
| $\sum_{i=1}^n$ | sum from i equals one through n | Add the indicated terms |
| $\prod_{i=1}^n$ | product from i equals one through n | Multiply the indicated terms |
| $n!,\binom nk$ | n factorial, n choose k | Ordered arrangements, unordered selection |
| $f\colon A\to B$ | f maps A to B | Domain and declared output space |
| $x_i,x^2,x^{(i)}$ | x sub i, x squared, x superscript parenthesized i | Entry, power, often an example index |
| $e^x,\exp x,\ln x$ | e to the x, exponential, natural log | A function and its inverse |
| $\Delta x$ | delta x | A finite change |
| $\lim_{x\to a}$ | limit as x approaches a | Nearby behavior |
| $\frac{dy}{dx}$ | derivative of y with respect to x | Local rate of change |
| $\frac{\partial L}{\partial w}$ | partial derivative of L with respect to w | Loss sensitivity to one weight |
| $\nabla_\theta L$ | gradient of L with respect to theta | All parameter slopes in order |
| $\int_a^b f(x)\,dx$ | integral from a to b of f of x with respect to x | Signed accumulation |
| $\arg\min_w L(w)$ | argument minimizing L over w | The minimizing input or set of inputs |
| $\min_w L(w)$ | minimum of L over w | The smallest attained output value |
| $A^\top,A^{-1}$ | transpose, inverse | Swap matrix axes, undo an invertible map |
| $u\cdot v,\lVert v\rVert_2$ | dot product, Euclidean norm | Weighted sum, vector length |
| $X\sim P$ | X follows P | Probability distribution |
| $P(A\mid B)$ | probability of A given B | Chance among B cases |
| $\mathbb E[X],\operatorname{Var}(X)$ | expectation, variance | Center and squared spread |
| $\bar x,\hat y$ | x bar, y hat | Often a sample mean and prediction |
| $\mathcal O(n)$ | big O of n | An asymptotic upper growth class |

## Greek letters you will encounter

| Symbol | Name | Common use in this book |
|---|---|---|
| $\alpha,\beta$ | alpha, beta | Significance level, coefficient or smoothing parameter |
| $\gamma$ | gamma | Discount factor |
| $\delta,\Delta$ | delta, capital delta | Tolerance or change |
| $\epsilon,\varepsilon$ | epsilon | Small positive number or noise term |
| $\eta$ | eta | Learning rate |
| $\theta,\phi$ | theta, phi | Parameters or angles |
| $\lambda$ | lambda | Rate, eigenvalue or penalty strength |
| $\mu,\sigma$ | mu, sigma | Population mean and standard deviation |
| $\Sigma$ | capital sigma | Sum symbol in a related form or a matrix of singular values |
| $\pi$ | pi | Circle constant or a policy in reinforcement learning |
| $\rho,\tau,\omega$ | rho, tau, omega | Smoothing coefficient, delay, angular frequency |