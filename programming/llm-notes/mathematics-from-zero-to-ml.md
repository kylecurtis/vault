# Mathematics from Zero to Machine Learning and AI

> [!info]
> Generated with ChatGPT Astra 6.3 (Medium)
>
> *A self-paced textbook for building models, reading research and thinking quantitatively*

Start with one question. A classifier gets 8 out of 10 photos right. A second test gives it 18 correct out of 30. How often was it right across both tests?

Write your answer down, even if it is a guess. You will revisit it after Lesson 5. Later you will ask a harder question about the same results. How much evidence do those 40 photos give you about performance on new ones?

## How to use this book

**For today, just do Lesson 1.** Keep a pencil or an empty note nearby. Cover the worked answer until you have made an attempt. You can stop at any checkpoint and return without following a schedule.

The seven volumes share one file. In Obsidian, use the outline to collapse a volume or search for a three-digit lesson number. Equations use dollar delimiters. The answer callouts can be unfolded in Reading view. In ordinary Markdown they appear as quoted text. All code is optional. Every complete C++ lab uses the standard library.

| Volume | Lessons | What you will be able to do |
|---|---|---|
| I · Numbers and algebra | 001–029 | Rearrange a model equation and check an estimate |
| II · Functions and space | 030–055 | Read a graph, rotate an image point and describe a wave |
| III · Linear algebra | 056–078 | Trace one prediction through a tensor calculation |
| IV · Chance and evidence | 079–114 | Measure uncertainty and evaluate a classifier |
| V · Calculus | 115–142 | Derive gradients through several operations |
| VI · Learning and information | 143–162 | Train a small model and measure prediction quality |
| VII · Signals and scientific computing | 163–200 | Analyze audio, read a paper and design an experiment |

### Choose a pace by what you can do

- If the arithmetic is familiar, try the exercises first. A correct answer with an explanation is a good reason to move on.
- If a formula feels opaque, say it aloud, substitute small numbers, and check the units. Use the notation reference at the end.
- A useful stopping point is the moment you can invent a different example and solve it. Write down the step you found hardest.
- On your next visit, solve one earlier question without looking. If you get stuck, revisit the single missing skill.
- Some advanced lessons introduce a field through one tractable problem. Their assumptions matter. You are free to leave them until a project needs them.

**Possible routes after the foundations**

| Goal | Read first | Then try |
|---|---|---|
| Classify photos | 001–043, 056–067, 079–088, 114 | Project A and Lab 12, then 115–125 and 134–151 for learning |
| Analyze underwater recordings | 001–055, 056–063, 079–114 | 163–179, then Project C |
| Understand language models | 001–043, 056–078, 079–096 | 115–162 and the attention calculation |
| Read scientific papers | 001–043, 056–078, 079–114 | 180, 193–194, 198–200. Return to calculus for derivations |

The examples use invented teaching data unless explicitly described as mathematical identities. A score on one of these small tables says nothing about a deployed system.

### Seven short translations for your first equations

| Written form | How to read it | What to do |
|---|---|---|
| $a+b$ | a plus b | Add |
| $a-b$ | a minus b | Subtract |
| $ab$, $a(b)$, $a\times b$ | a times b when both are numbers | Multiply |
| $a/b$, $\frac{a}{b}$ | a divided by b | Divide the whole top by the whole bottom, with $b\ne0$ |
| $x^2$ | x squared | Multiply x by itself |
| $x_2$ | x sub two | Select the entry labeled 2 |
| $f(x)$ | f of x | Apply the named function f to the input x |

Letters are placeholders until the surrounding text gives them a role. When a formula contains several operations, write one new line per operation. You never have to do the whole calculation mentally.

The small flow diagrams are optional. If your Markdown viewer displays their source, the surrounding worked examples contain the same information.

# Volume I · Numbers and algebra

## A · Counting, comparing and estimating

### 001 · Numbers and mathematical notation

A number describes quantity. A numeral is how you write it. In $305$, the 3 means three hundreds, the 0 holds the tens place, and the 5 counts ones. To the right of a decimal point, places represent tenths, hundredths and so on.

**Worked example** $305.24=300+5+2/10+4/100$. The symbol $=$ says both sides have the same value. Read $2<5$ as “two is smaller than five.” The wider end faces the larger number.

**Try it**  Write 47.06 as a sum of place values. Which is larger, 0.6 or 0.57?

> [!success]- Worked solution · 001
> There are four tens, seven ones, zero tenths and six hundredths. $47.06=40+7+6/100$. Write $0.6=0.60$. Sixty hundredths exceeds fifty-seven, so $0.6>0.57$.

### 002 · Arithmetic and order of operations

Addition combines, subtraction measures a difference, multiplication scales, and division asks how many equal parts or groups. Evaluate parentheses first, then powers, then multiplication and division from left to right, then addition and subtraction from left to right.

**Worked example** Three batches contain eight images each and two images are discarded. $3\times8-2=24-2=22$. In $3(8-2)$ the parentheses mean discard two from every batch. You get $3\times6=18$. Touching parentheses indicate multiplication.

**Try it**  Evaluate $24\div4\times2$ and $24\div(4\times2)$. Why does order matter?

> [!success]- Worked solution · 002
> The first gives $6\times2=12$. The second gives $24\div8=3$. The denominator of the second expression is the entire product.

### 003 · Signed numbers and direction

On a number line, right means larger. Adding a negative moves left. Subtracting a number reverses the movement that adding it would make. For products and quotients, matching signs give a positive result and opposite signs give a negative result when both values are nonzero.

**Worked example** A prediction of 7 against a target of 10 gives signed error $7-10=-3$. Another error of $+3$ makes the sum zero even though both predictions missed. This is why a plain mean signed error can hide mistakes.

**Try it**  Calculate $-2-(-5)$ and $(-2)(-5)$. What is the error if a model predicts 12 instead of 9?

> [!success]- Worked solution · 003
> Subtracting $-5$ moves five right from $-2$, giving 3. The product is $+10$. Prediction minus target is $12-9=+3$, an overestimate.

### Number line · Walk the operation

| Position | −3 | −2 | −1 | 0 | 1 | 2 | 3 |
|---|---|---|---|---|---|---|---|
| Start at −2 | | **Start** | | | | | |
| Add 3 | | | step 1 | step 2 | **step 3** | | |
| From 1 subtract 2 | | | **step 2** | step 1 | | | |

Start at −2, add 3 and subtract 2. You end at −1. Now start at 1 and move left three steps. You should return to −2.

### 004 · Fractions, decimals and percentages

In $a/b$, the denominator $b$ names the number of equal parts in a whole and the numerator $a$ counts parts. Division by zero is undefined. Multiplying top and bottom by the same nonzero number preserves the value. A percentage counts hundredths.

**Worked example** $3/4=75/100=0.75=75\%$. To add fractions, give them equal-sized pieces. $1/2+1/3=3/6+2/6=5/6$. To multiply, take a fraction of a fraction. Half of $2/3$ is $1/3$.

**Try it**  Convert $7/20$ to a percentage. How many quarter-sized pieces fit in $3/2$?

> [!success]- Worked solution · 004
> Multiply numerator and denominator by five to get $35/100=35\%$. Division by a nonzero fraction multiplies by its reciprocal, so $(3/2)/(1/4)=(3/2)\times4=6$. Check that six quarters make one and a half.

### 005 · Ratios, rates and weighted averages

A ratio compares amounts. A rate compares different units, such as images per second. To combine success rates, count successes and opportunities separately. Bigger groups contribute more observations.

**Worked example** Return to the opening question. The accuracies were $8/10=80\%$ and $18/30=60\%$. Combined accuracy is $(8+18)/(10+30)=26/40=65\%$. Averaging the two percentages gives 70%, which answers a different question about equally weighted tests.

**Try it**  A model labels 120 clips in 30 seconds. At the same rate, how long for 500? Accuracy rises from 60% to 75%. Find the percentage-point and relative increases.

> [!success]- Worked solution · 005
> The rate is $120/30=4$ clips per second. Time is $500/4=125$ seconds. The gain is 15 percentage points. Relative to the old value it is $15/60=25\%$.

### 006 · Factors, multiples and prime numbers

A factor divides a whole number exactly. A multiple is a whole-number product. A prime is an integer greater than one with only 1 and itself as positive factors. Factoring helps when a tensor must split evenly across attention heads.

**Worked example** $24=2\times2\times2\times3$ and $18=2\times3\times3$. Their greatest common divisor uses the shared factors $2\times3=6$. The least common multiple uses enough factors to make both, $2^3\times3^2=72$.

**Try it**  Can width 96 split evenly into 6 heads? Into 7? Find the smallest positive width divisible by 6 and 8.

> [!success]- Worked solution · 006
> $96/6=16$ features per head. $7\times13=91$ leaves 5. Since $6=2\times3$ and $8=2^3$, the smallest shared multiple is $2^3\times3=24$.

### 007 · Powers and exponents

$2^3$ means three factors of two. The base is 2 and the exponent is 3. Joining products adds exponents, so $a^m a^n=a^{m+n}$ for positive integer powers. Dividing cancels matching factors. For nonzero $a$, $a^0=1$ and $a^{-n}=1/a^n$.

**Worked example** $2^5/2^3=2^{5-3}=4$. Repeatedly dividing by 2 gives $2^1=2$, $2^0=1$, $2^{-1}=1/2$. A square image with twice the width and height contains $2^2=4$ times the pixels.

**Try it**  Evaluate $3^2\times3^3$, $(-3)^2$ and $-3^2$. What fraction is $2^{-4}$?

> [!success]- Worked solution · 007
> The product is $3^5=243$. Parentheses give $(-3)(-3)=9$. Without them the minus applies after squaring, giving $-9$. Finally $2^{-4}=1/16$.

### 008 · Roots and radicals

A square root reverses squaring for nonnegative numbers. $\sqrt{25}$ designates the nonnegative root 5. The equation $x^2=25$ has both 5 and $-5$ as solutions. A cube root reverses cubing and can accept a negative input.

**Worked example** A square grid has 1,024 pixels. Its side is $\sqrt{1024}=32$ because $32^2=1024$. For positive numbers $a^{1/2}=\sqrt a$. In general $\sqrt{a^2}$ is the size of $a$ without its sign.

**Try it**  Simplify $\sqrt{72}$ by taking out a square factor. Is $\sqrt{9+16}=\sqrt9+\sqrt{16}$?

> [!success]- Worked solution · 008
> $72=36\times2$, so $\sqrt{72}=6\sqrt2$. The proposed equality gives $5=3+4$, which is false. Roots distribute over products of nonnegative numbers, generally not over sums.

### 009 · Scientific notation

Write a nonzero quantity as a number of magnitude at least one and less than ten times a power of ten. A positive exponent moves the decimal right, a negative one left. In code, `3e-4` means $3\times10^{-4}$.

**Worked example** $0.0003=3\times10^{-4}$. Ten million weights at four bytes each need $(1\times10^7)(4\times10^0)=4\times10^7$ bytes. That is 40 million bytes.

**Try it**  Write 0.000025 in scientific notation. Multiply it by $4\times10^6$.

> [!success]- Worked solution · 009
> $0.000025=2.5\times10^{-5}$. Multiply the leading values to get 10 and add the exponents to get 1. Then $10\times10^1=100$.

### 010 · Absolute value and distance

$|x|$ measures the distance from $x$ to zero. Distance between two numbers is $|a-b|$. Swapping the two arguments changes the sign inside but leaves distance unchanged.

**Worked example** Errors $-3$ and $+1$ have mean signed error $(-3+1)/2=-1$. Their mean absolute error is $(3+1)/2=2$. The latter tells you the typical size of the misses.

**Try it**  Solve $|x-4|=3$. Which predictions are within 0.5 of 10, including the endpoints?

> [!success]- Worked solution · 010
> Move three left or right from 4 to get 1 or 7. The inequality $|x-10|\le0.5$ gives $9.5\le x\le10.5$.

### 011 · Number families and binary representation

Natural numbers count, integers include negatives, rational numbers are ratios of integers with nonzero denominator, and real numbers also include values such as $\sqrt2$. Binary is a way of writing numbers in base two. From the right, its place values are 1, 2, 4, 8 and so on.

**Worked example** $1101_2=1(8)+1(4)+0(2)+1(1)=13$. Eight bits provide $2^8=256$ distinct patterns, representing 0 through 255 when unsigned. An extra end-of-document ID 256 needs more space.

**Try it**  Write 19 in binary. What is the largest unsigned number in ten bits?

> [!success]- Worked solution · 011
> $19=16+2+1$, so $10011_2$. Ten bits give $2^{10}=1024$ patterns. Starting from zero makes the largest value 1,023.

### 012 · Precision, rounding and approximation

Rounding keeps a limited number of digits. Absolute error is $|\text{estimate}-\text{reference}|$. Relative error divides that by the magnitude of a nonzero reference. Keep extra digits until the final calculation.

**Worked example** Round $1/3$ to 0.33 before multiplying by three and you get 0.99. Multiply the exact fraction by three first and you get 1. An error of 0.01 matters differently for a quantity of 0.02 than for one of 200.

**Try it**  Approximate 2.50 by 2.45. Find absolute and relative error. Why is relative error awkward at zero?

> [!success]- Worked solution · 012
> Absolute error $|2.45-2.50|=0.05$. Relative error $0.05/2.50=0.02=2\%$. A zero reference would require division by zero. Use an absolute tolerance near zero.

### 013 · Units and dimensional analysis

Carry units through arithmetic. Multiplying by a conversion ratio equal to one changes the units without changing the quantity. Cancel identical units above and below the fraction bar. Add only quantities with compatible units.

**Worked example** A recording at 48,000 samples per second for 10 seconds has 480,000 samples per channel. At 2 bytes per sample and two channels it needs 1,920,000 bytes before headers. One MB is $10^6$ bytes. One MiB is $2^{20}$ bytes.

**Try it**  At 2,000 images per minute, how many seconds for 5,000 images? Express 16,777,216 bytes in MiB.

> [!success]- Worked solution · 013
> $5000/2000=2.5$ minutes. Multiply by 60 seconds per minute to get 150 seconds. Divide by $1,048,576$ bytes per MiB to get 16 MiB.

### 014 · Logic and reasoning

A statement can be true or false. “And” requires both conditions. Inclusive “or” requires at least one. Negation reverses truth. An implication $A\Rightarrow B$ rules out the case where $A$ holds and $B$ fails. Its reverse needs separate justification.

**Worked example** If a positive integer is divisible by four, then it is even. The reverse fails for 6. One counterexample defeats a universal claim. A hundred successful model tests establish those cases only.

**Try it**  Negate “every prediction is correct.” If a test failure implies a bug under a sound test, does passing that test prove no bug exists?

> [!success]- Worked solution · 014
> The negation is “at least one prediction is wrong.” A bug in an untested case can coexist with a pass. The implication gives no such guarantee.

## B · Turn words into equations

### 015 · Variables and constants

A variable stands for a value that can change. A constant stays fixed in the current calculation. A parameter is a number that shapes a rule. In training a parameter changes between updates and usually stays fixed during a single prediction.

**Worked example** In $\hat y=wx+b$, read $\hat y$ as “y hat,” the predicted value. Given $w=2$, $b=3$ and input $x=4$, the prediction is $2(4)+3=11$. The true observed value is usually called $y$.

**Try it**  With the same parameters predict at $x=0$ and $x=-2$. Which parameter is the prediction at zero?

> [!success]- Worked solution · 015
> At zero the product vanishes, so $\hat y=3$. At $-2$ it is $-4+3=-1$. The bias $b$ sets the output at zero.

### 016 · Expressions and like terms

An expression describes a quantity. An equation claims two expressions are equal. A coefficient multiplies a variable. Terms with the same variable powers can be collected by adding coefficients.

**Worked example** $3x+2+5x-1=(3+5)x+(2-1)=8x+1$. The term $x^2$ cannot merge with $x$ this way. Substitute a number to catch errors in a proposed simplification.

**Try it**  Simplify $2a+3b-a+4b$. Verify at $a=2,b=1$.

> [!success]- Worked solution · 016
> Collect the coefficients to get $(2-1)a+(3+4)b=a+7b$. Substitution gives 9. Directly, $4+3-2+4=9$.

### 017 · Distributing and factoring

Multiplication distributes over addition, $a(b+c)=ab+ac$. Factoring reverses that operation. A minus sign outside parentheses multiplies every term inside by $-1$.

**Worked example** $2(x+3)-(x-4)=2x+6-x+4=x+10$. Also $(x+2)^2=(x+2)(x+2)=x^2+4x+4$. The middle term appears twice.

**Try it**  Expand $(x-3)^2$ and factor $6x+9$.

> [!success]- Worked solution · 017
> Multiplying term by term gives $x^2-3x-3x+9=x^2-6x+9$. The common factor 3 gives $3(2x+3)$.

### 018 · Solving linear equations

Keep equality true by doing the same reversible operation to both sides. Undo additions before undoing the multiplication enclosing the unknown. Check by substitution in the original equation.

**Worked example** From $3x+5=20$, subtract 5 on both sides to get $3x=15$. Divide both sides by 3. Then $x=5$. Check $3(5)+5=20$.

**Try it**  Solve $4(x-2)=2x+6$. What happens to $x$ in $2x+1=2x+3$?

> [!success]- Worked solution · 018
> Expand to $4x-8=2x+6$. Subtract $2x$, add 8, then divide by 2 to get $x=7$. The second equation reduces to $1=3$, so no value works.

### 019 · Rearranging formulas

Treat the desired quantity as the unknown. Move everything else using reversible operations. Before dividing, identify values that would make the denominator zero.

**Worked example** If the number of targets processed is $N=BTKS$, with batch $B$, sequence length $T$, accumulation $K$ and updates $S$, divide by $BTK$ to get $S=N/(BTK)$. For 10,240 targets with $B=2,T=256,K=4$, $S=10240/2048=5$.

**Try it**  Rearrange $y=wx+b$ for $w$. Find $w$ for $x=3,y=11,b=2$. What if $x=0$?

> [!success]- Worked solution · 019
> Subtract $b$ and divide by $x$ to obtain $w=(y-b)/x=9/3=3$. At $x=0$, $y=b$ leaves every weight possible, while $y\ne b$ leaves none.

### 020 · Inequalities

An inequality describes a range. Adding the same number preserves order. Multiplying or dividing by a negative reverses order because it reflects the number line.

**Worked example** $-2x<6$ gives $x>-3$. Check $x=0$ works and $x=-4$ fails. A resource budget usually gives an upper bound with a nonnegative coefficient.

**Try it**  A program needs 3 GiB plus 1.5 GiB per example. With 14 GiB usable, what is the largest whole batch in this simplified model?

> [!success]- Worked solution · 020
> $3+1.5B\le14$ gives $B\le11/1.5\approx7.33$. Seven consumes 13.5 GiB. Eight consumes 15 GiB and exceeds the budget.

### 021 · Simultaneous equations

Two observations can determine two unknowns when the equations carry independent information. Elimination subtracts equations to remove one variable.

**Worked example** A run takes $t=a+bn$ seconds for $n$ batches. Observations give $a+2b=11$ and $a+5b=23$. Subtract the first from the second to get $3b=12$, so $b=4$ and $a=11-8=3$.

**Try it**  Solve $x+y=8$ and $x-y=2$. Would $2x+2y=16$ supply independent information if used instead of the second equation?

> [!success]- Worked solution · 021
> Add the equations to obtain $2x=10$, hence $x=5$ and $y=3$. Doubling the first equation repeats it, leaving many possible pairs.

### 022 · Polynomials

A polynomial adds terms whose variable powers are nonnegative integers. Its degree is the highest power with a nonzero coefficient. Comparing high powers helps predict how computation changes with input size.

**Worked example** $C(T)=2T^2+3T+1$ contains quadratic, linear and constant terms. $C(10)=231$ and $C(20)=861$. Doubling $T$ quadruples the quadratic contribution but only doubles the linear contribution.

**Try it**  Evaluate $x^3-2x+4$ at $x=-2$. What degree remains in $(x^2+3x)-(x^2-x)$?

> [!success]- Worked solution · 022
> $(-2)^3-2(-2)+4=-8+4+4=0$. The squares cancel and $3x+x=4x$, which has degree one.

### 023 · Factoring into simpler pieces

If two factors multiply to zero, at least one is zero. This converts a product equation into smaller equations. The identity $a^2-b^2=(a-b)(a+b)$ follows by expanding and canceling the cross terms.

**Worked example** To factor $x^2-5x+6$, seek two numbers that add to $-5$ and multiply to 6. They are $-2,-3$. So $(x-2)(x-3)=0$ gives $x=2$ or 3.

**Try it**  Factor $x^2-16$ and solve $x^2=5x$. Why might dividing by $x$ lose a solution?

> [!success]- Worked solution · 023
> $x^2-16=(x-4)(x+4)$. The second equation gives $x(x-5)=0$, with roots 0 and 5. Dividing by $x$ silently excludes zero.

### 024 · Quadratic equations

For $ax^2+bx+c=0$ with $a\ne0$, divide by $a$, move the constant and add $(b/(2a))^2$ to both sides. This completes a square, $(x+b/(2a))^2=(b^2-4ac)/(4a^2)$. Taking both square roots gives the quadratic formula.

**Worked example**

$$
x=\frac{-b\pm\sqrt{b^2-4ac}}{2a}
$$

For $x^2+2x-3=0$, the expression under the root is $4+12=16$. Thus $x=(-2\pm4)/2$, giving 1 and $-3$.

**Try it**  Solve $x^2-6x+9=0$. How many real roots does $x^2+1=0$ have?

> [!success]- Worked solution · 024
> The first expression is $(x-3)^2$, giving a repeated root at 3. In the second, a real square cannot equal $-1$. Complex numbers revisit this in Lesson 163.

### 025 · Rational expressions

A ratio of polynomials is a rational expression. Only common factors may cancel. Keep every original denominator restriction even after simplification.

**Worked example** $(x^2-1)/(x-1)=(x-1)(x+1)/(x-1)=x+1$ for $x\ne1$. At 1 the original expression is undefined. A numerical routine must decide explicitly what to do there.

**Try it**  Simplify $(2x+6)/(x+3)$ and $1/x+1/(2x)$.

> [!success]- Worked solution · 025
> Factor the numerator as $2(x+3)$, leaving 2 when $x\ne-3$. The second expression is $2/(2x)+1/(2x)=3/(2x)$ for $x\ne0$.

### 026 · Exponential equations

In exponential growth or decay, each step multiplies by a constant factor. If a value starts at $A$ and the factor is $r$, after $n$ steps it is $Ar^n$. When both sides are powers of the same positive base other than one, equate the exponents.

**Worked example** A learning rate starts at 0.008 and halves every stage. To reach 0.001, solve $0.008(1/2)^n=0.001$. The ratio is $1/8=(1/2)^3$, so three stages suffice.

**Try it**  Solve $4^x=32$. What fraction remains after two successive reductions of 20%?

> [!success]- Worked solution · 026
> Write $4^x=2^{2x}$ and $32=2^5$. Then $x=5/2$. Each reduction leaves a factor 0.8, so $0.8^2=0.64$, or 64%.

### 027 · Logarithms and natural logarithms

A logarithm answers “which exponent?” Read $\log_b a=c$ as $b^c=a$. For real logarithms use $a>0$, $b>0$, $b\ne1$. The natural logarithm $\ln$ uses $e\approx2.71828$. The function $\exp(x)$ means $e^x$.

**Worked example** $\log_2 8=3$. Since multiplying powers adds exponents, $\ln(ab)=\ln a+\ln b$ for positive inputs. This turns products of many token probabilities into manageable sums. There is no corresponding rule for $\ln(a+b)$.

**Try it**  Find $\log_2(1/16)$. Solve $3^x=7$ using a calculator.

> [!success]- Worked solution · 027
> $1/16=2^{-4}$ gives $-4$. Take natural logs, $x\ln3=\ln7$. Divide by $\ln3$ to get $x\approx1.7712$.

### 028 · Sequences and series

A sequence lists values in order. A series adds the values. An arithmetic sequence adds a fixed difference. A geometric sequence multiplies by a fixed ratio. Indexing from zero, the first $n$ geometric terms end at $ar^{n-1}$.

**Worked example** Let $S=1+r+\cdots+r^{n-1}$. Subtract $rS$ to cancel the middle terms. $(1-r)S=1-r^n$, so $S=(1-r^n)/(1-r)$ for $r\ne1$. If $|r|<1$, the remaining power approaches zero as $n$ grows.

**Try it**  Add $1+1/2+1/4+1/8$. What does the sum approach if you keep going?

> [!success]- Worked solution · 028
> The first four terms give $(1-1/16)/(1-1/2)=15/8=1.875$. The infinite sum approaches $1/(1-1/2)=2$.

### 029 · Summation and product notation

Read $\sum_{i=1}^{n}x_i$ as “sum x sub i from i equals one through n.” The subscript names an entry. The symbol $\prod$ uses multiplication instead. In C++ a sum starts at zero and a product at one.

**Worked example** For $x=(2,3,5)$, $\sum_i x_i=10$, $\sum_i x_i^2=4+9+25=38$, but $(\sum_i x_i)^2=100$. The parentheses change what is squared.

**Try it**  Compute $\prod_{i=1}^3 x_i$ and $(1/3)\sum_{i=1}^3(x_i-3)^2$ for the same entries.

> [!success]- Worked solution · 029
> The product is $2\times3\times5=30$. Deviations from 3 are $-1,0,2$. Their squares sum to 5, so the requested average is $5/3$.

## Lab 1 · Your first measurement program

Every numbered lab with code is a complete program. Save one at a time as `lab.cpp`. If you use GCC on Linux, compile and run in that file's directory.

```bash
g++ -std=c++20 -O2 -Wall -Wextra -pedantic lab.cpp -o lab
./lab
```

`int` holds whole numbers, `double` holds approximate real values and `std::cout` prints. A loop repeats a calculation. `double(correct)` converts the count before division so the fraction survives.

```cpp
#include <iostream>
int main() {
    int correct = 8 + 18;
    int attempts = 10 + 30;
    double accuracy = double(correct) / attempts;
    std::cout << 100 * accuracy << "%\n";
    double rate = 0.008;
    for (int stage = 0; stage < 3; ++stage) rate *= 0.5;
    std::cout << rate << '\n';
}
```

Expect `65%` and `0.001`. Remove the conversion and observe the first result. C++ integer division truncates 26/40 to zero before the result gets stored as a double. Restore the conversion.

**Pause here.** Can you calculate a weighted accuracy, solve for the number of updates and explain why $2^{-3}$ is positive? If so, take the next volume at your own pace.

# Volume II · Functions, geometry and waves

## C · Read a model as a function

### 030 · Functions

A function assigns exactly one output to each allowed input. $f(x)$ means “f evaluated at x.” Two different inputs may share an output. Name a rule once and you can reuse it throughout a calculation.

**Worked example** If $f(x)=2x+1$, then $f(3)=2(3)+1=7$. A model with fixed parameters can map a photo to a vector of scores. That vector is one output even though it has many entries.

**Try it**  For $g(x)=x^2$, compare $g(-3)$ and $g(3)$. Is this still a function?

> [!success]- Worked solution · 030
> Both outputs are 9. Each input determines exactly one value, so yes. Recovering the original sign from 9 alone is impossible.

### 031 · Domain, output and range

The domain is the set of allowed inputs. The range consists of the outputs actually reached. A codomain is a declared set of possible outputs that can be larger than the range. Square brackets include endpoints and round brackets exclude them.

**Worked example** For $f(x)=\sqrt{x-2}$ in real numbers, require $x-2\ge0$. The domain is $[2,\infty)$ and the range is $[0,\infty)$. A predicted probability must land in $[0,1]$.

**Try it**  Find the domain of $1/(x-4)$ and of $\ln(x+2)$.

> [!success]- Worked solution · 031
> Exclude 4 from the first domain because of division by zero. Require $x+2>0$ for the second, giving $x>-2$.

### 032 · Cartesian coordinates

An ordered pair $(x,y)$ gives the horizontal coordinate first, then the vertical. The axes cross at the origin $(0,0)$. Conventional graphs increase upward. Image arrays often start at the top left, with row indices increasing downward.

**Worked example** On a Cartesian grid, moving from $(2,5)$ to $(6,3)$ changes $x$ by $+4$ and $y$ by $-2$. The symbol $\Delta$ means final minus initial.

**Try it**  In an image indexed as `image[row][column]`, where is the pixel at column 7, row 2? Which direction does increasing row move?

> [!success]- Worked solution · 032
> Use `image[2][7]`. Under the top-left convention, increasing the row moves downward. Mixing coordinate systems can flip a detection box.

### 033 · Reading graphs

Read the axes, units, scale and sample locations before interpreting a curve. A line between observations may be an interpolation. Extending a pattern beyond the measured range is extrapolation.

**Worked example** At updates 0, 100 and 200, losses are 4, 2 and 1. The absolute drops are 2 then 1. Both intervals halve the loss. Equal relative changes appear as equal vertical steps on a logarithmic axis.

**Try it**  Estimate loss at update 150 by straight-line interpolation. Does the table prove loss will reach 0.5 at update 300?

> [!success]- Worked solution · 033
> Halfway between 2 and 1 is 1.5. The next halving is a hypothesis. Three observed values cannot guarantee future behavior.

### 034 · Linear and affine functions

A straight line has form $y=mx+b$. The multiplier $m$ sets its slope and $b$ its vertical intercept. Strictly, a linear map sends zero to zero. Adding a nonzero bias makes the rule affine. Many ML libraries call both linear layers.

**Worked example** A file costs 8 ms to open plus 2 ms per block. $t(n)=2n+8$. Four blocks take 16 ms. Doubling to eight takes 24 ms because opening happens only once.

**Try it**  Find $t(0)$ and $t(10)$. Is the rule linear in the strict sense?

> [!success]- Worked solution · 034
> The times are 8 and 28 ms. Since $t(0)=8$, this is affine.

### 035 · Slopes and intercepts

For two distinct horizontal positions the slope is $m=(y_2-y_1)/(x_2-x_1)$. Use the same subtraction order twice. Substitute either point into $b=y-mx$ to find the intercept.

**Worked example** Through $(2,9)$ and $(5,15)$ the slope is $(15-9)/(5-2)=2$. The intercept is $9-2(2)=5$. Units are output units per input unit.

**Try it**  Find the line through $(1,7)$ and $(3,3)$. What if both horizontal coordinates were the same but the heights differed?

> [!success]- Worked solution · 035
> $m=(3-7)/(3-1)=-2$, and $b=7-(-2)=9$. The line is $y=-2x+9$. A vertical line has undefined slope and cannot assign one height per horizontal input.

### 036 · Polynomial shapes

The graph of $y=x^2$ is a parabola. Moving it horizontally and vertically gives $a(x-h)^2+k$. Its turning point is $(h,k)$ since the square becomes zero at $x=h$. For $a>0$ this is a minimum.

**Worked example** $L(w)=w^2-6w+11=(w-3)^2+2$. This loss cannot fall below 2. Even the best weight can leave residual error.

**Try it**  Find the minimum of $2(x+1)^2+5$. What happens if the leading 2 becomes $-2$?

> [!success]- Worked solution · 036
> At $x=-1$ the square vanishes, leaving 5. With the negative multiplier this becomes a maximum and the function has no lower bound.

### 037 · Exponential functions

An exponential $f(x)=a b^x$ with $a>0$ grows for $b>1$ and decays for $0<b<1$. Equal input steps multiply the output by equal factors. A line adds equal amounts instead.

**Worked example** A quantity falls from 80 to 40 to 20. The factor is $1/2$. After three intervals $80(1/2)^3=10$. Exponential decay with positive starting value never reaches zero in exact arithmetic.

**Try it**  A model's error falls by 10% per round. Starting at 50, find the value after three rounds.

> [!success]- Worked solution · 037
> Each round keeps 90%. $50(0.9)^3=50(0.729)=36.45$. Subtracting five each time would assume a constant absolute change.

### 038 · Logarithmic functions

The log reverses exponential growth. Multiplying the input by a fixed factor adds a constant to the log. For $x>0$, $\log_b x=\ln x/\ln b$. This follows by taking natural logs of $b^y=x$.

**Worked example** $\log_{10}(10)=1$ and $\log_{10}(1000)=3$. A two-unit increase on a base-ten log scale corresponds to a hundredfold increase in the original quantity.

**Try it**  How many doublings take 5 to 160? Why can't a log plot include exact zero?

> [!success]- Worked solution · 038
> $160/5=32=2^5$, so five doublings. A positive base raised to any finite real power stays positive. Zero has no finite real logarithm.

### 039 · Piecewise functions

A piecewise rule uses different calculations in different regions. A neural network's rectified linear unit, ReLU, outputs zero for negative inputs and passes positive inputs through.

**Worked example**

$$
\operatorname{ReLU}(x)=\max(0,x)=\begin{cases}0&x\le0\\x&x>0\end{cases}
$$

On $[-2,0,3]$ this produces $[0,0,3]$. The graph has a corner at zero.

**Try it**  Calculate $\operatorname{ReLU}(x)+\operatorname{ReLU}(-x)$ at $-4,0,2$. What familiar function is it?

> [!success]- Worked solution · 039
> The outputs are $0+4$, $0+0$ and $2+0$. In either sign region one branch keeps the magnitude. Their sum is $|x|$.

### 040 · Composition

Composition sends one function's output into another. In $(g\circ f)(x)=g(f(x))$ work from inside out. The output of $f$ must fit the input expected by $g$.

**Worked example** Let $f(x)=2x+1$ and $g(x)=x^2$. Then $g(f(2))=5^2=25$ while $f(g(2))=2(4)+1=9$. Neural layers also depend on order.

**Try it**  For $h(x)=\max(0,x)$, compute $h(f(-2))$ and $f(h(-2))$.

> [!success]- Worked solution · 040
> $f(-2)=-3$ so the first output is 0. In the second, $h(-2)=0$, then $f(0)=1$.

### 041 · Inverse functions

An inverse undoes a function on its range. To recover a unique input, distinct inputs must give distinct outputs. $f^{-1}(x)$ means the inverse function here. $1/f(x)$ is the reciprocal.

**Worked example** For $y=3x-6$, add 6 and divide by 3. Therefore $f^{-1}(y)=(y+6)/3$. Check $f^{-1}(f(4))=(6+6)/3=4$.

**Try it**  How can you restrict $f(x)=x^2$ to make the square root its inverse? Can ordinary ReLU recover a negative input?

> [!success]- Worked solution · 041
> Restrict the domain to $x\ge0$. Then $\sqrt{x^2}=x$. ReLU maps every negative input to zero, so recovery is ambiguous.

### 042 · Transformations of graphs

For $g(x)=a f(x-h)+k$, the old input zero is reached when $x=h$. Thus $h$ shifts the graph horizontally, $a$ scales its height and $k$ shifts it vertically. A negative $a$ reflects it vertically too.

**Worked example** For $g(x)=-2(x-3)^2+1$, the top is at $(3,1)$. One step to either side gives $-2+1=-1$.

**Try it**  Where does the point $(2,5)$ on $f$ move on $g(x)=3f(x+4)-1$?

> [!success]- Worked solution · 042
> Solve $x+4=2$ for $x=-2$. The new height is $3(5)-1=14$. The point moves to $(-2,14)$.

### 043 · Mathematical modeling

A model makes assumptions explicit. Choose a measurable output, inputs with units and a rule. Compare predictions with observations. A residual is often defined as observed minus predicted. State your sign convention.

**Worked example** A speed model predicts $t(n)=2+0.5n$ seconds. At $n=10$ it predicts 7 seconds. Observing 8 gives residual $8-7=1$. Positive residuals growing with input size may indicate a missing term.

**Try it**  For $n=20$ and 40, observed times are 14 and 30. Compute residuals and suggest a measurement before extrapolating.

> [!success]- Worked solution · 043
> Predictions are 12 and 22, leaving 2 and 8 seconds. Repeat trials at intermediate sizes, check whether memory limits are crossed and compare another rule on fresh measurements.

### Graph lab · Plot three different rules

Draw axes through zero. Put one dot at every listed pair, then draw each curve separately. Use equal tick spacing. The table is also a reusable visual check on your sketch.

| $x$ | $2x+1$ | $x^2$ | $\max(0,x)$ |
|---:|---:|---:|---:|
| −2 | −3 | 4 | 0 |
| −1 | −1 | 1 | 0 |
| 0 | 1 | 0 | 0 |
| 1 | 3 | 1 | 1 |
| 2 | 5 | 4 | 2 |

Cover the rule names. Identify the constant slope, the mirror symmetry and the flat negative half. If you can describe all three, you can already reason about several components of a neural network.

## D · Geometry, rotations and periodic motion

### 044 · Geometric building blocks

A point is a location. A segment joins two endpoints. Length uses ordinary units, area uses square units and volume uses cubic units. A rectangular region of width $w$ and height $h$ contains $wh$ unit squares.

**Worked example** A 640 by 480 image contains 307,200 pixels. Halving both dimensions leaves $320\times240=76,800$ pixels, a quarter of the original area. Three color channels triple the number of values.

**Try it**  How many channel values are in a 224 by 224 RGB image? What if both sides double?

> [!success]- Worked solution · 044
> $224^2=50,176$ pixels and $3(50,176)=150,528$ values. Doubling both sides multiplies this by four to get 602,112.

### 045 · Distance and magnitude

Measure displacement by subtracting corresponding coordinates. The straight-line distance is the square root of the sum of squared differences. A grid path restricted to horizontal and vertical moves uses the sum of absolute differences, called Manhattan distance.

**Worked example** Between $(1,2)$ and $(4,6)$ the changes are 3 and 4. Straight-line distance is $\sqrt{3^2+4^2}=5$. Grid distance is $3+4=7$. Your choice of distance changes which examples count as neighbors.

**Try it**  Find both distances from $(2,3)$ to $(-1,3)$.

> [!success]- Worked solution · 045
> The differences are $-3$ and 0. Straight distance is $\sqrt9=3$ and grid distance is $3+0=3$. Moving along a single axis makes them equal.

### 046 · Degrees and radians

One full turn is 360 degrees. A radian measures arc length divided by radius. Circumference is $2\pi r$, so a turn contains $2\pi$ radians. Multiply degrees by $\pi/180$ to convert them. Most C++ trigonometric functions expect radians.

**Worked example** A quarter turn is $90\pi/180=\pi/2$. On a radius of 4 it traces arc length $r\theta=4(\pi/2)=2\pi$.

**Try it**  Convert $30^\circ$ to radians and $3\pi/2$ to degrees.

> [!success]- Worked solution · 046
> $30\pi/180=\pi/6$. Multiply the second quantity by $180/\pi$ to get $270^\circ$.

### 047 · Why the Pythagorean theorem works

In a right triangle the two shorter sides $a,b$ meet at a right angle. The opposite side $c$ is the hypotenuse. Arrange four identical copies inside a square of side $a+b$, leaving a central square whose sides each have length $c$.

**Worked example** The outer area equals four triangles plus the center. $(a+b)^2=4(ab/2)+c^2$. Expand and subtract $2ab$ to leave $a^2+b^2=c^2$. This is the formula behind Lesson 45.

**Try it**  A right triangle has hypotenuse 13 and leg 5. Find the other leg.

> [!success]- Worked solution · 047
> $b^2=13^2-5^2=169-25=144$. A length is nonnegative, so $b=12$.

### 048 · Triangles and similar shapes

A triangle has interior angles summing to $180^\circ$ in the ordinary plane. Equal corresponding angles give similar triangles. Their corresponding lengths differ by one common scale factor.

**Worked example** An object 2 m high casts a 3 m shadow. Another object casts a 12 m shadow under the same angle on level ground. The factor is $12/3=4$, so the height is 8 m. Similarity also underlies simple camera projection.

**Try it**  A triangle with base 6 and height 4 is enlarged by factor 3. What is its new area?

> [!success]- Worked solution · 048
> Original area is $6(4)/2=12$. New dimensions are 18 and 12, giving area 108. Length triples and area grows by $3^2=9$.

### 049 · Sine, cosine and tangent

From an acute angle $\theta$ in a right triangle, label the sides opposite, adjacent and hypotenuse. Define sine as opposite over hypotenuse, cosine as adjacent over hypotenuse and tangent as opposite over adjacent. Similar triangles explain why these ratios depend only on the angle.

**Worked example** With opposite 3, adjacent 4 and hypotenuse 5, $\sin\theta=3/5$, $\cos\theta=4/5$, $\tan\theta=3/4$. Dividing sine by cosine cancels the hypotenuse.

**Try it**  A ray of length 10 rises at $30^\circ$. Given $\sin30^\circ=1/2$ and $\cos30^\circ=\sqrt3/2$, find its horizontal and vertical changes.

> [!success]- Worked solution · 049
> Horizontal change is $10\cos30^\circ=5\sqrt3\approx8.66$. Vertical change is $10\sin30^\circ=5$.

### 050 · The unit circle

Center a circle of radius one at the origin. Starting from the positive horizontal axis, move counterclockwise by angle $\theta$. The endpoint is $(\cos\theta,\sin\theta)$. This extends the triangle ratios to negative angles and complete turns.

**Worked example** A half turn reaches $(-1,0)$ and three quarters reaches $(0,-1)$. Thus $\cos\pi=-1$ and $\sin(3\pi/2)=-1$.

**Try it**  Find the coordinates at $-\pi/2$ and $2\pi$. Which coordinate is the sine?

> [!success]- Worked solution · 050
> A clockwise quarter turn ends at $(0,-1)$ and a full turn returns to $(1,0)$. Sine is the second coordinate.

| Angle in radians | 0 | $\pi/2$ | $\pi$ | $3\pi/2$ | $2\pi$ |
|---|---:|---:|---:|---:|---:|
| Horizontal · cosine | 1 | 0 | −1 | 0 | 1 |
| Vertical · sine | 0 | 1 | 0 | −1 | 0 |

### 051 · Trigonometric identities

An identity holds throughout its domain. The circle equation $x^2+y^2=1$ gives $\cos^2\theta+\sin^2\theta=1$. Reflecting across the horizontal axis leaves cosine unchanged and reverses sine.

**Worked example** If $\cos\theta=0.6$, then $\sin^2\theta=1-0.36=0.64$. The sine could be $+0.8$ or $-0.8$ depending on the half of the circle.

**Try it**  When $\theta$ is between $\pi$ and $3\pi/2$ and $\sin\theta=-3/5$, find cosine.

> [!success]- Worked solution · 051
> Its magnitude is $\sqrt{1-9/25}=4/5$. That part of the circle has negative horizontal coordinates, so $\cos\theta=-4/5$.

### 052 · Periodic functions

A positive period $T$ satisfies $f(t+T)=f(t)$ for every $t$. The smallest positive period, when it exists, is the fundamental period. Frequency in hertz counts cycles per second and equals $1/T$ for a period measured in seconds.

**Worked example** If each cycle lasts 0.004 seconds, the frequency is $1/0.004=250$ Hz. The sine function repeats after $2\pi$ radians, so $\sin(2\pi ft)$ completes $f$ cycles in one second.

**Try it**  What is the period of a 50 Hz wave in milliseconds? How many cycles occur in 0.3 seconds?

> [!success]- Worked solution · 052
> $1/50=0.02$ seconds, or 20 ms. The wave makes $50(0.3)=15$ cycles.

### 053 · Waves, amplitude and phase

A useful signal is $y(t)=A\sin(2\pi ft+\phi)+c$. Amplitude $A\ge0$ measures deviation from the center, $f$ sets frequency, phase $\phi$ sets where the cycle starts and $c$ shifts the center.

**Worked example** For $2\sin(2\pi 5t+\pi/2)+1$, the signal starts at 3, ranges from $-1$ to 3 and repeats every 0.2 seconds. Doubling amplitude leaves frequency unchanged.

**Try it**  For $3\sin(4\pi t)-2$ find frequency, range and initial value.

> [!success]- Worked solution · 053
> Match $4\pi=2\pi f$ to get 2 Hz. The range is $-2\pm3$, or $[-5,1]$. Sine starts at zero, so the initial value is $-2$.

### 054 · Two-dimensional transformations

Translation adds a displacement. Scaling multiplies coordinates. For counterclockwise rotation, the original horizontal unit step becomes $(\cos\theta,\sin\theta)$ and the vertical step becomes $(-\sin\theta,\cos\theta)$. Combine $x$ copies of the first with $y$ copies of the second.

**Worked example** $x'=x\cos\theta-y\sin\theta$ and $y'=x\sin\theta+y\cos\theta$. At $90^\circ$ this gives $(-y,x)$. To rotate around a different center, subtract the center, rotate, then add it back.

**Try it**  Rotate $(4,2)$ counterclockwise by a quarter turn around $(1,1)$.

> [!success]- Worked solution · 054
> Relative coordinates are $(3,1)$. Rotate to $(-1,3)$, then add $(1,1)$ to obtain $(0,4)$.

### 055 · Three-dimensional geometry

A third coordinate adds depth. Apply the distance rule in the horizontal plane, then combine that length with the vertical change using a second right triangle. The result is $\sqrt{(\Delta x)^2+(\Delta y)^2+(\Delta z)^2}$.

**Worked example** The point $(2,3,6)$ is $\sqrt{4+9+36}=7$ units from the origin. In a simple pinhole camera with focal length $f$, a point at positive depth $Z$ projects to $(fX/Z,fY/Z)$ relative to the image center by similar triangles.

**Try it**  With $f=100$, project $(2,1,10)$ and $(2,1,20)$. What changed?

> [!success]- Worked solution · 055
> The projections are $(20,10)$ and $(10,5)$. Doubling depth halves the offsets. Depth cannot be recovered uniquely from one projected point.

## Lab 2 · One rotation, two applications

The same rotation rule moves an image landmark and rotates a pair of features in rotary position encoding. This program checks whether the distance from the origin survives a rotation.

```cpp
#include <cmath>
#include <iostream>
#include <numbers>
int main() {
    double x = 3, y = 4, a = std::numbers::pi / 2;
    double u = x * std::cos(a) - y * std::sin(a);
    double v = x * std::sin(a) + y * std::cos(a);
    std::cout << u << ' ' << v << ' ' << std::hypot(u,v) << '\n';
    return std::abs(std::hypot(x,y) - std::hypot(u,v)) > 1e-10;
}
```

Expect approximately `-4 3 5`. Change the angle to $\pi/3$. The coordinates change, but the length stays five. Expand $u^2+v^2$ to see the two cross terms cancel and use Lesson 51.

# Volume III · Linear algebra, matrices and tensors

## E · Features as directions

### 056 · Scalars

A scalar is one number. A score, temperature or learning rate can be a scalar. What matters is the role it plays. A scalar can scale every entry of a larger collection or summarize that collection.

**Worked example** A training batch produces losses 1, 2 and 6. Their mean $(1+2+6)/3=3$ is one scalar. A scalar loss supplies a single objective for optimization but hides which example contributed the biggest error.

**Try it**  Two batches have means 2 and 5 and sizes 3 and 6. Find the mean across all examples.

> [!success]- Worked solution · 056
> Recover totals $2(3)=6$ and $5(6)=30$. Divide 36 by 9 to get 4.

### 057 · Vectors

A vector is an ordered list of components. It can represent a displacement or a collection of features. $\mathbb R^3$ means all real three-component vectors. Coordinate order and units must agree between examples.

**Worked example** A short recording might become $[2,300,0.4]$ for seconds, dominant frequency in Hz and normalized amplitude. A frequency difference of 100 can numerically overwhelm the other features. Scaling choices affect distance.

**Try it**  Which two entries swap if you change the order to frequency, duration, amplitude? Why does a trained model care?

> [!success]- Worked solution · 057
> The first two swap, giving $[300,2,0.4]$. The weights learned for seconds would now multiply hertz. The shape alone would still pass a check.

### 058 · Vector addition and subtraction

Combine corresponding coordinates of equally shaped vectors. The difference $b-a$ is the displacement from $a$ to $b$. Addition of compatible features also appears inside residual connections.

**Worked example** For $a=[1,-2]$ and $b=[4,2]$, $b-a=[3,4]$. Adding that change back gives $[1,-2]+[3,4]=[4,2]$.

**Try it**  A layer predicts an update $[-0.2,0.3]$ for input $[1,2]$. What does the residual sum produce?

> [!success]- Worked solution · 058
> Add entry by entry to get $[0.8,2.3]$. A zero update would preserve both original features.

### 059 · Scalar multiplication and weighted combinations

Scale every coordinate by the same number. A negative scalar reverses direction. A weighted average uses nonnegative coefficients summing to one, so it lies between the inputs for two vectors.

**Worked example** $0.75[2,0]+0.25[0,4]=[1.5,0]+[0,1]=[1.5,1]$. Attention builds combinations of value vectors using learned weights.

**Try it**  Find the midpoint of $[2,6]$ and $[8,0]$. What happens if both weights are 1 instead?

> [!success]- Worked solution · 059
> Use 0.5 each to get $[5,3]$. With ones the sum is $[10,6]$, twice the midpoint.

### 060 · Norms and normalization

The Euclidean norm $\|v\|_2=\sqrt{\sum_i v_i^2}$ generalizes distance. Divide a nonzero vector by its norm to get a unit vector with the same direction. The one-norm $\|v\|_1=\sum_i|v_i|$ measures a different size.

**Worked example** For $[3,4]$ the norms are 5 and 7 respectively. The unit vector is $[0.6,0.8]$, whose squared components sum to one. A zero vector has no unique direction.

**Try it**  Normalize $[-5,12]$. What is its one-norm before normalization?

> [!success]- Worked solution · 060
> The length is $\sqrt{25+144}=13$, giving $[-5/13,12/13]$. The one-norm is $5+12=17$.

### 061 · Dot products

Multiply corresponding components and sum. $x\cdot w=\sum_i x_iw_i$ returns a scalar. Positive and negative products can cancel. For nonzero vectors a zero dot product means perpendicular directions.

**Worked example** $[2,1]\cdot[3,-1]=6-1=5$. A neuron then adds a bias, for example $5+0.5=5.5$. A zero weight makes its associated feature irrelevant to that particular sum.

**Try it**  Find the dot product of $[3,4]$ and $[-4,3]$. What is $v\cdot v$ for $v=[3,4]$?

> [!success]- Worked solution · 061
> The first is $-12+12=0$. The second is $9+16=25$, which equals the square of the norm.

### 062 · Cross products

For two ordinary three-dimensional vectors the cross product produces a perpendicular vector. For $a=(a_1,a_2,a_3)$ and $b=(b_1,b_2,b_3)$ use $(a_2b_3-a_3b_2,a_3b_1-a_1b_3,a_1b_2-a_2b_1)$. Its length is the area of their parallelogram.

**Worked example** $(2,0,0)\times(0,3,0)=(0,0,6)$. The two input vectors could be edges of a surface. Their cross product supplies a normal direction used in 3D vision.

**Try it**  Reverse the order and compute the triangle area formed by those two edges.

> [!success]- Worked solution · 062
> The vector becomes $(0,0,-6)$. Reversing order reverses direction. Triangle area is half the parallelogram area, $6/2=3$.

### 063 · Cosine similarity

For nonzero vectors $a,b$, $\cos\theta=(a\cdot b)/(\|a\|_2\|b\|_2)$. Divide out both lengths to compare directions alone. The result runs from $-1$ to 1 and is not a probability.

**Worked example** For query $[1,0]$ and candidate $[3,4]$, similarity is $3/(1\times5)=0.6$. Replacing the candidate by $[30,40]$ changes its dot product tenfold but leaves the cosine unchanged.

**Try it**  Which is more directionally similar to $[1,0]$, $[2,0]$ or $[10,10]$? Which has the larger raw dot product?

> [!success]- Worked solution · 063
> Cosines are 1 and $1/\sqrt2\approx0.707$, so the first wins. Dot products are 2 and 10, so the second wins by that measure. Choose deliberately when retrieving similar recordings.

## F · Matrices as maps

### 064 · Matrices and shapes

A matrix is a rectangular table. In $A\in\mathbb R^{m\times n}$, read “A is a real matrix with m rows and n columns.” $A_{ij}$ selects row $i$, column $j$. These lessons count from one in equations unless stated otherwise. C++ indices start at zero.

**Worked example**

$$
A=\begin{bmatrix}2&1&0\\4&3&7\end{bmatrix}
$$

It has shape $2\times3$. $A_{23}=7$. Its two rows could represent two observations with three features each.

**Try it**  Where is $A_{21}$ in a flat zero-based C++ row-major array?

> [!success]- Worked solution · 064
> It is the value 4. Skip one entire row of length 3, then zero more entries, so use index 3.

### 065 · Matrix arithmetic

Addition, subtraction and elementwise multiplication operate on corresponding entries. Multiplying a whole matrix by a scalar scales every entry. In ML, broadcasting may implicitly reuse one row across many examples.

**Worked example** Adding bias $[10,-1]$ to rows $[1,2]$ and $[3,4]$ gives $[11,1]$ and $[13,3]$. Think of copying the bias row twice even if the library avoids an actual copy.

**Try it**  Multiply those original two rows elementwise by $[2,0]$. What information disappears?

> [!success]- Worked solution · 065
> The results are $[2,0]$ and $[6,0]$. All second features are suppressed. This operation is sometimes called gating.

### 066 · Matrix multiplication

For $A$ of shape $m\times k$ and $B$ of shape $k\times n$, each output entry is a row dotted with a column. $C_{ij}=\sum_{r=1}^k A_{ir}B_{rj}$. The shared length disappears, leaving $m\times n$.

**Worked example**

$$
\begin{bmatrix}2&1\\0&4\end{bmatrix}\begin{bmatrix}3&2&0\\-1&1&5\end{bmatrix}=\begin{bmatrix}5&5&5\\-4&4&20\end{bmatrix}
$$

The bottom left is $0(3)+4(-1)=-4$. A network computes many feature scores with one product.

**Try it**  What shape results from $[8,64]$ times $[64,10]$? How many scalar multiplications does the elementary algorithm perform?

> [!success]- Worked solution · 066
> There are 8 rows of 10 outputs. Each uses 64 products, giving $8(10)(64)=5120$ multiplications. Reversing the matrices fails because 10 and 8 differ.

### 067 · Transposition

$A^\top$ exchanges rows and columns. The entry at $(i,j)$ moves to $(j,i)$. Transposing a product reverses the order, $(AB)^\top=B^\top A^\top$. Each original row-column comparison is read from the other direction.

**Worked example** Queries $Q$ and keys $K$ both have shape $[5,8]$. $QK^\top$ has shape $[5,5]$. Each of five queries receives five scores, one per key.

**Try it**  What shape is $Q^\top K$? Does it represent the same comparisons?

> [!success]- Worked solution · 067
> $[8,5]$ times $[5,8]$ yields $[8,8]$. It pairs feature columns over positions, a different operation.

### 068 · Identity and inverse matrices

The square identity matrix $I$ has ones on its diagonal and zeros elsewhere. Multiplication by $I$ preserves a compatible matrix. A square matrix $A$ is invertible if a matrix $A^{-1}$ undoes it, giving $AA^{-1}=A^{-1}A=I$.

**Worked example** A diagonal map that multiplies coordinates by 2 and 4 is undone by multipliers $1/2$ and $1/4$. A zero multiplier destroys a coordinate. No inverse can recover arbitrary missing information.

**Try it**  Solve $Ax=[6,12]^\top$ for that diagonal map. Is reversing each individual entry a general matrix inverse rule?

> [!success]- Worked solution · 068
> Divide each coordinate by its scale to get $[3,3]^\top$. Entrywise reciprocals fail for general matrices. In computations, solve $Ax=b$ directly when you only need $x$.

### 069 · Determinants

A square matrix's determinant measures signed volume scaling. In two dimensions use $ad-bc$ for rows $[a,b]$ and $[c,d]$. Its magnitude gives area scaling. A negative sign reverses orientation. Zero means the map collapses at least one direction.

**Worked example** Rows $[2,1]$ and $[4,2]$ give $2(2)-1(4)=0$. The second output always equals twice the first. Both cannot independently describe the input.

**Try it**  Find the determinant of the map with rows $[0,1]$ and $[1,0]$. Interpret it.

> [!success]- Worked solution · 069
> $0(0)-1(1)=-1$. It exchanges coordinates, preserving area while reversing orientation.

### 070 · Gaussian elimination

Represent equations by rows of coefficients plus the right side. Swapping rows, multiplying one by a nonzero value or adding a multiple of another row preserves the solution set. Create zeros below leading entries and solve upward.

**Worked example** For $2x+y=7$ and $4x+3y=17$, subtract twice the first equation from the second. This leaves $y=3$. Back-substitute to get $2x=4$, so $x=2$.

**Try it**  Eliminate $x$ from $x+2y=8$ and $3x+5y=21$.

> [!success]- Worked solution · 070
> Subtract three times the first from the second to get $-y=-3$, so $y=3$. Then $x=8-6=2$. Check $3(2)+5(3)=21$.

### 071 · Linear independence

Vectors are independent when the only combination summing to zero has all coefficients zero. Otherwise one can be built from the others. Redundant input columns can make fitted weights ambiguous.

**Worked example** $[2,4]=2[1,2]$, so $2[1,2]-[2,4]=[0,0]$. If one column is meters and another is the same quantity in centimeters, they do not supply two independent measurements.

**Try it**  Are $[1,1]$ and $[1,-1]$ independent?

> [!success]- Worked solution · 071
> Set $a[1,1]+b[1,-1]=0$. The two equations give $a+b=0$ and $a-b=0$. Adding gives $2a=0$, then $b=0$. They are independent.

### 072 · Vector spaces and bases

A real vector space allows addition and real scaling while staying inside the space. The span is everything obtainable by linear combinations. A basis is an independent spanning set. Its size is the dimension.

**Worked example** The standard basis $[1,0],[0,1]$ gives coordinates $[3,1]$ for the point $(3,1)$. In the basis $[1,1],[1,-1]$, that same point has coefficients 2 and 1 because $2[1,1]+[1,-1]=[3,1]$.

**Try it**  Does the set of points with $y=2x+1$ form a vector subspace? What about $y=2x$?

> [!success]- Worked solution · 072
> The first excludes zero, so it fails. The second consists of all multiples of $[1,2]$. Sums and scaled points remain on that line.

### 073 · Linear transformations

A linear map respects sums and scaling, $T(au+bv)=aT(u)+bT(v)$. In column-vector convention the columns of its matrix show where basis vectors land. Applying $A$ and then $B$ produces $BAx$.

**Worked example** Scaling the horizontal coordinate by two sends $[1,0]^\top$ to $[2,0]^\top$. A quarter turn then gives $[0,2]^\top$. Rotation first and scaling second gives $[0,1]^\top$. Matrix order matters.

**Try it**  Is translation by $[1,2]$ linear? Give the shortest decisive test.

> [!success]- Worked solution · 073
> Zero is sent to $[1,2]$, violating $T(0)=0$. Translation is affine. Combining purely linear network layers without an activation would still leave a linear map.

### 074 · Rank and null spaces

Rank counts independent output directions. The null space contains inputs mapped to zero. For a matrix with $n$ columns, rank plus null-space dimension equals $n$. Independent directions either contribute to the output or can be chosen to lie in the null space.

**Worked example** $T(x,y,z)=(x+y,z)$ has rank 2. Null inputs satisfy $x=-y$ and $z=0$. They form a line spanned by $(1,-1,0)$, so $2+1=3$.

**Try it**  Two input vectors differ by $(3,-3,0)$. Can this map distinguish them?

> [!success]- Worked solution · 074
> The difference maps to $(0,0)$. By linearity, both outputs are identical. No downstream layer seeing only this output can recover that difference.

### 075 · Eigenvalues and eigenvectors

A nonzero vector $v$ satisfying $Av=\lambda v$ is an eigenvector. The scalar $\lambda$ is its eigenvalue. The transformation keeps the vector on its original line, possibly reversing it or collapsing it to zero. Solve $\det(A-\lambda I)=0$ to find candidate values for a square matrix.

**Worked example** For rows $[2,1]$ and $[1,2]$, applying the matrix to $(1,1)$ gives $(3,3)$. Applying it to $(1,-1)$ gives $(1,-1)$. The eigenvalues are 3 and 1.

**Try it**  What happens after three applications to $(1,1)$? Why must an eigenvector be nonzero?

> [!success]- Worked solution · 075
> Repeated scaling gives $3^3(1,1)=(27,27)$. Zero satisfies the equation for every scalar, so it would not identify any particular direction.

### 076 · Singular value decomposition

SVD writes a real matrix as $A=U\Sigma V^\top$. In the full form $V^\top$ reorients the input, the rectangular diagonal matrix $\Sigma$ stretches along perpendicular axes and $U$ reorients the output. The nonnegative stretches are singular values. Their squares are eigenvalues of $A^\top A$.

**Worked example** For a diagonal map with entries 5 and 1, keeping only the largest singular component gives diagonal entries 5 and 0. Input $(2,3)$ goes from output $(10,3)$ to $(10,0)$. Compression loses the second direction.

**Try it**  For a $100\times80$ matrix, how many values are stored in two rank-4 factors of shapes $100\times4$ and $4\times80$ if scales are folded into a factor?

> [!success]- Worked solution · 076
> $400+320=720$ values instead of 8,000. That is 9% of the original. The approximation quality depends on how much the discarded directions matter.

### 077 · Tensors, axes and strides

In ML code a tensor is a multidimensional array. Its number of axes is sometimes called rank, which is different from matrix rank. In contiguous row-major layout the last axis changes fastest. A stride is the number of stored entries skipped by moving one step along an axis.

**Worked example** For shape $[B,T,D]=[2,3,4]$ the strides are $[12,4,1]$. Zero-based index $[1,2,3]$ has offset $1(12)+2(4)+3=23$. The 24th entry is the last.

**Try it**  Split a $[2,3,12]$ tensor into three heads of width four. How do you obtain $[2,3_{\text{heads}},3_{\text{time}},4]$?

> [!success]- Worked solution · 077
> Reshape into batch, time, heads, features and then exchange the time and heads axes. Both middle lengths happen to equal three. An unchanged printed shape can conceal an incorrect axis order.

### 078 · Principal component analysis

PCA finds perpendicular directions of greatest variation in centered observations. Subtract column means, then take an SVD of the centered data matrix with observations in rows. The first right singular vector gives the direction maximizing the sum of squared projections among unit directions.

**Worked example** For $(1,1),(2,2),(3,3)$ the mean is $(2,2)$. Centered rows are $(-1,-1),(0,0),(1,1)$. Project onto $(1,1)/\sqrt2$ by dot product to obtain $-\sqrt2,0,\sqrt2$. One coordinate preserves all variation.

**Try it**  Project these centered observations onto $(1,-1)/\sqrt2$. Why fit the centering and axes using only training data?

> [!success]- Worked solution · 078
> Every dot product is zero. The second direction adds nothing here. Using held-out observations to choose the representation would let evaluation information influence training. Also check units before PCA because scale changes variation.

## Lab 3 · From vectors to attention

A query scores three keys. Suppose their scaled dot products are $[0,\ln2,0]$. Exponentiate and divide each result by their sum. This operation is **softmax**. The exponentials are $[1,2,1]$. Dividing each by their sum of 4 gives weights $[0.25,0.5,0.25]$. Combine the corresponding value vectors.

```cpp
#include <algorithm>
#include <array>
#include <cmath>
#include <iostream>
int main() {
    std::array<double,3> score{0, std::log(2.0), 0};
    double value[3][2] = {{2,0}, {0,4}, {2,2}};
    double maximum = *std::max_element(score.begin(),score.end());
    double sum = 0;
    for (double& s : score) {
        s = std::exp(s - maximum);
        sum += s;
    }
    for (int j=0; j<2; ++j) {
        double output = 0;
        for (int i=0; i<3; ++i) output += score[i] / sum * value[i][j];
        std::cout << output << '\n';
    }
}
```

Expect 1 and 2.5. For the second feature the arithmetic is $0.25(0)+0.5(4)+0.25(2)=2.5$. Subtracting the maximum multiplies all exponentials by the same factor, which cancels in the ratio and prevents overflow. If the third key is in the future, omit it from the numerator **and denominator**. The new answer is $[2/3,8/3]$.

**Checkpoint.** Can you explain why the output has two features although there are three scores? The number of keys determines how many weights you need. The width of each value determines the output width.

# Volume IV · Probability, statistics and evidence

## G · Reasoning before the outcome is known

### 079 · Randomness and uncertainty

A random experiment has a collection of possible outcomes, called its sample space. An event is a subset of those outcomes. A probability model assigns chances before the outcome is observed. It can describe uncertainty even when the recorded sound already exists and we have not yet listened.

**Worked example** Flip two fair independent coins. The ordered outcomes are HH, HT, TH and TT. Exactly one head occurs in HT and TH. Counting outcomes works here because all four have equal probability.

**Try it**  List the outcomes with at least one head. Is “two heads” as likely as “one head”?

> [!success]- Worked solution · 079
> HH, HT and TH give $3/4$. Two heads has one outcome, $1/4$. One head has two outcomes, $1/2$. Group labels alone do not tell you their probabilities.

### 080 · Sets and events

A set contains distinct elements. $x\in A$ means membership. $A\cup B$ includes either event, $A\cap B$ includes both and $A^c$ means outside $A$ within the sample space. The empty set $\varnothing$ has no elements.

**Worked example** Among clips numbered 1 through 5, calls occur in $A=\{1,3,4\}$ and vessel noise in $B=\{2,3,4\}$. Both occur in $\{3,4\}$. At least one occurs in $\{1,2,3,4\}$.

**Try it**  Which clips contain calls without vessel noise? Which contain neither?

> [!success]- Worked solution · 080
> $A\cap B^c=\{1\}$. The complement of the union is $\{5\}$. A clip can belong to more than one sound category.

### 081 · Counting possibilities

Multiply the number of choices at successive steps when each step offers the stated number. $n!$ means $n(n-1)\cdots1$ with $0!=1$. Ordered choices without replacement give $n!/(n-k)!$. If order is irrelevant, divide by the $k!$ rearrangements, giving $\binom nk$.

**Worked example** Select two distinct microphones from five. For a first and second microphone there are $5(4)=20$ orders. For an unordered pair there are $20/2=10$ choices.

**Try it**  How many groups of three can be formed from six? How many length-three sequences from six symbols if repetition is allowed?

> [!success]- Worked solution · 081
> $\binom63=6(5)(4)/(3(2)(1))=20$. With repetition and order there are $6^3=216$ sequences.

### 082 · Probability rules

Probabilities are nonnegative, and the whole space has probability one. Complementary events add to one. For overlapping events, $P(A\cup B)=P(A)+P(B)-P(A\cap B)$ because the overlap was counted twice.

**Worked example** Of 100 images, 40 contain water, 30 boats and 20 both. The union contains $40+30-20=50$ images. Sampling uniformly gives probability 0.5.

**Try it**  What is the probability of water without boats? Of neither?

> [!success]- Worked solution · 082
> Water only occurs in $40-20=20$ images, so 0.2. Neither occurs in $100-50=50$, so 0.5.

### 083 · Independence and dependence

Events are independent if $P(A\cap B)=P(A)P(B)$. Knowing one happened then leaves the other's chance unchanged when the conditioning event is possible. Mutually exclusive events cannot occur together. Two mutually exclusive events with positive probabilities are dependent.

**Worked example** A bag contains two red markers and one blue. With replacement the chance of two reds is $(2/3)^2=4/9$. Without replacement the first red leaves one red among two markers, giving $(2/3)(1/2)=1/3$.

**Try it**  If $P(A)=0.4$, $P(B)=0.5$ and $P(A\cap B)=0.1$, are they independent?

> [!success]- Worked solution · 083
> Independence would give $0.4(0.5)=0.2$. The actual overlap is 0.1, so no. Nearby windows from one recording often share information too.

### 084 · Conditional probability

$P(A\mid B)$ means the chance of $A$ among cases where $B$ happened. Restrict the denominator to $B$. The definition $P(A\mid B)=P(A\cap B)/P(B)$ requires $P(B)>0$.

**Worked example** Among 100 clips, 20 contain a call, 30 trigger an alert and 15 do both. $P(\text{alert}\mid\text{call})=15/20=0.75$. Reversing the question gives $P(\text{call}\mid\text{alert})=15/30=0.5$.

**Try it**  How many calls were missed? What fraction of clips without a call raised an alert?

> [!success]- Worked solution · 084
> Misses are $20-15=5$. False alerts are $30-15=15$ among $100-20=80$ clips without calls. The false-positive rate is $15/80=18.75\%$.

### 085 · Bayes' theorem and rare events

Write the same joint probability two ways, $P(A\mid B)P(B)=P(B\mid A)P(A)$. Divide by $P(B)$ to reverse the conditioning. The prior $P(A)$ describes what you knew before the observation. The posterior $P(A\mid B)$ incorporates it.

**Worked example** In 10,000 windows, 1% contain calls. A detector finds 90% of calls and falsely alerts on 5% of noncalls. It finds $100(0.9)=90$ real calls and emits $9900(0.05)=495$ false alerts. A random alert has probability $90/(90+495)\approx15.38\%$ of being real.

**Try it**  At the same detection rates, suppose 10% of the 10,000 windows contain calls. What fraction of alerts are real?

> [!success]- Worked solution · 085
> There are 900 true alerts and $9000(0.05)=450$ false ones. The fraction becomes $900/1350=2/3$. Changing prevalence alone can substantially change the experience of a person reviewing alerts.

### Visual check · Keep the denominator visible

| Actual condition | Alert | No alert | All |
|---|---:|---:|---:|
| Call | 90 | 10 | 100 |
| No call | 495 | 9,405 | 9,900 |
| Total | 585 | 9,415 | 10,000 |

Read across the first row to ask how often calls are found. Read down the alert column to ask how often alerts are trustworthy. Review this table again in Lesson 114.

### 086 · Random variables

A random variable maps each outcome to a number. Uppercase $X$ names the rule. Lowercase $x$ usually denotes an observed or proposed value. A discrete variable takes separated values. A continuous model allows an interval of values.

**Worked example** For two coin flips, let $X$ count heads. TT maps to 0, HT and TH map to 1, HH maps to 2. Different outcomes can share one value of $X$.

**Try it**  For two fair independent flips, find $P(X\ge1)$ and $P(X=1)$.

> [!success]- Worked solution · 086
> Three outcomes give at least one head, so $3/4$. Two give exactly one, so $2/4=1/2$.

### Probability tree · Multiply along a path, add across outcomes

```mermaid
flowchart TD
    A["10,000 windows"] -->|"1 percent"| B["100 with calls"]
    A -->|"99 percent"| C["9,900 without calls"]
    B -->|"90 percent"| D["90 true alerts"]
    B -->|"10 percent"| E["10 misses"]
    C -->|"5 percent"| F["495 false alerts"]
    C -->|"95 percent"| G["9,405 correct rejections"]
```

Each branch uses the count at its own starting point. Five percent of the large group produces more alerts than ninety percent of the small group. Add the two alert leaves to get the review queue of 585.

### 087 · Expected value

The expectation of a discrete variable is the probability-weighted mean $\mathbb E[X]=\sum_x xP(X=x)$ when the sum exists. It describes a long-run average under the model. It may never occur as an individual outcome.

**Worked example** A review takes one minute 80% of the time and six minutes otherwise. Expected time is $1(0.8)+6(0.2)=2$ minutes. For 50 reviews the expected total is 100 minutes by linearity of expectation.

**Try it**  A missed call has cost 8 units and a false alarm costs 1. Which is cheaper in expectation when the probability of a call is 0.2 and correct actions cost zero?

> [!success]- Worked solution · 087
> Alerting costs $1(0.8)=0.8$ on average. Staying silent costs $8(0.2)=1.6$. Under those assumed costs, alert.

### 088 · Variance and standard deviation

Variance is expected squared distance from the mean, $\operatorname{Var}(X)=\mathbb E[(X-\mu)^2]$. Standard deviation $\sigma$ is its square root, restoring the original units. Expanding the square gives $\mathbb E[X^2]-\mu^2$.

**Worked example** Equally likely values 2 and 6 have mean 4. Deviations are $-2,+2$, squares 4 and 4, so variance is 4 and standard deviation is 2.

**Try it**  If $Y=3X+10$, find its mean, variance and standard deviation for the same $X$.

> [!success]- Worked solution · 088
> Values become 16 and 28. The mean is 22. Deviations are $-6,+6$, so variance is 36 and standard deviation 6. Translation changes the center, scaling changes the spread.

### 089 · Discrete distributions

A probability mass function assigns probability to each allowed value and sums to one. The cumulative distribution $F(x)=P(X\le x)$ accumulates mass up to and including $x$.

**Worked example** Let $X$ take 0, 1 and 2 with probabilities 0.2, 0.5 and 0.3. Then $F(1)=0.7$ and $\mathbb E[X]=0+0.5+0.6=1.1$.

**Try it**  Find $P(X>0)$ and $F(1.7)$. Could you replace 0.3 by 0.4 without any other change?

> [!success]- Worked solution · 089
> $1-0.2=0.8$. There is no value between 1 and 2, so $F(1.7)=0.7$. The change would give total probability 1.1, which is invalid.

### 090 · Continuous distributions

For an ordinary continuous density, probability is area under a nonnegative curve whose total area is one. A single exact point has zero width and zero probability. Density height can exceed one. Integration in Lesson 128 gives a general way to compute areas.

**Worked example** A flat density of height 4 on $[0,0.25]$ has area $4(0.25)=1$. Between 0.05 and 0.15 the probability is $4(0.10)=0.4$.

**Try it**  Find the chance of a value between 0.20 and 0.30 under that density.

> [!success]- Worked solution · 090
> Only 0.20 through 0.25 lies in the support. Area is $4(0.05)=0.2$. Outside the support the height is zero.

### 091 · Uniform distributions

In a discrete uniform model each of $n$ outcomes receives $1/n$. In a continuous uniform model on $[a,b]$ with $b>a$, equal lengths have equal probabilities and the density is $1/(b-a)$.

**Worked example** A random start chosen uniformly between 2 and 12 seconds has probability $(7-4)/(12-2)=0.3$ of landing between 4 and 7. Uniform time sampling tends to draw more windows from long recordings.

**Try it**  Two files last 10 and 90 minutes. Compare the chance of choosing the short file under uniform file selection versus uniform instant selection.

> [!success]- Worked solution · 091
> Uniform files gives $1/2$. Uniform instants gives $10/(10+90)=1/10$. Your sampling procedure determines which population the model sees.

### 092 · Bernoulli and binomial models

A Bernoulli variable is 1 with probability $p$ and 0 otherwise. A binomial count sums $n$ independent Bernoulli trials with the same $p$. Exactly $k$ successes have probability $\binom nk p^k(1-p)^{n-k}$ because every arrangement has the same probability.

**Worked example** For three independent trials with $p=0.8$, exactly two successes have probability $3(0.8)^2(0.2)=0.384$. The expected count is $np=2.4$.

**Try it**  Find the probability of at least one success and explain why the formula can fail for overlapping clips.

> [!success]- Worked solution · 092
> Subtract the chance of zero successes, $1-(0.2)^3=0.992$. Overlapping clips can contain the same event, violating independence.

### 093 · Normal distributions

A normal distribution is a symmetric bell curve described by mean $\mu$ and positive standard deviation $\sigma$. A z-score $z=(x-\mu)/\sigma$ measures distance from the mean in standard deviations. In a normal model roughly 68% lie within one and 95% within two standard deviations.

**Worked example** For mean 50 and standard deviation 5, a value of 60 has $z=2$. Standardizing a skewed distribution changes its scale, but it can remain skewed.

**Try it**  Recover $x$ for $z=-1.5$, $\mu=100$ and $\sigma=8$. Would the 95% rule be universal?

> [!success]- Worked solution · 093
> Invert the formula, $x=\mu+z\sigma=100-12=88$. The rule depends on an approximately normal shape.

### 094 · Poisson counts

A Poisson model describes event counts over a fixed exposure under assumptions such as independent increments and a constant average rate. With expected count $\lambda$, $P(X=k)=e^{-\lambda}\lambda^k/k!$. Its mean and variance are both $\lambda$.

**Worked example** If the rate is two events per hour, a 30-minute interval has $\lambda=1$. The probability of no event is $e^{-1}\approx0.368$. Calls occurring in bursts can violate this model.

**Try it**  At the same rate, what is the chance of at least one event in a full hour?

> [!success]- Worked solution · 094
> For one hour $\lambda=2$. Subtract the zero count, $1-e^{-2}\approx0.865$. This calculation is conditional on the assumed process.

### 095 · Joint and marginal probability

A joint distribution assigns chances to combinations. Sum over an unwanted variable to obtain a marginal distribution. Conditional probabilities divide a joint entry by the appropriate marginal.

**Worked example** Let probabilities for (rain,call), (rain,quiet), (dry,call), (dry,quiet) be 0.06, 0.24, 0.14, 0.56. Then $P(\text{call})=0.20$ and $P(\text{rain})=0.30$.

**Try it**  Compute $P(\text{call}\mid\text{rain})$. Are the two binary events independent in this example?

> [!success]- Worked solution · 095
> $0.06/0.30=0.20$. This equals the marginal call probability. Equivalently $0.30(0.20)=0.06$, so yes under this constructed distribution.

### 096 · Random sampling in software

A pseudorandom engine generates a deterministic sequence from a seed. A distribution maps its outputs into the form you want. With replacement, an item can be drawn repeatedly. Without replacement it cannot return in the same draw sequence.

**Worked example** To sample categories with probabilities 0.2, 0.5 and 0.3, divide $[0,1)$ at 0.2 and 0.7. A uniform draw 0.64 selects the second. Interval lengths equal the required probabilities.

**Try it**  Which categories receive 0.19, 0.20 and 0.93 under left-inclusive intervals? Why keep a seed?

> [!success]- Worked solution · 096
> The assignments are first, second and third. The seed helps reproduce an experiment in the same environment. Repeat with independent seeds to estimate sensitivity.

## Lab 4 · Simulate the rare-call problem

```cpp
#include <iostream>
#include <random>
int main() {
    std::mt19937 rng(42);
    std::bernoulli_distribution call(0.01), detect(0.90), false_alarm(0.05);
    int alerts = 0, true_alerts = 0;
    for (int i=0; i<1000000; ++i) {
        bool present = call(rng);
        bool alarm = present ? detect(rng) : false_alarm(rng);
        alerts += alarm;
        true_alerts += present && alarm;
    }
    if (alerts == 0) return 1;
    std::cout << double(true_alerts)/alerts << '\n';
}
```

The simulated precision should be near 0.154. Change prevalence to 0.10, predict the change first and rerun. Simulation checks the arithmetic of your assumptions. Real recordings are needed to check the assumptions themselves.

## H · Learning from finite observations

### 097 · Populations and samples

The population is what you want to make a claim about. The sample is what you observed. A population parameter is a fixed property you want to know. A sample statistic estimates it. The sampling unit matters more than the file count.

**Worked example** A million overlapping windows from one afternoon may describe that afternoon very precisely. They offer little independent information about a different season or recording site.

**Try it**  You want performance on unseen microphones. Should you split by random windows or by microphone?

> [!success]- Worked solution · 097
> Hold out whole microphones. If neighboring devices record the same events, group those events as well. Choose a split that reflects the actual deployment question.

### 098 · Mean, median and mode

The mean is the sum divided by count. The median is the middle sorted value, averaging the two middle values for even counts. The mode is a most frequent value. There can be several modes.

**Worked example** For $1,2,2,3,42$, the mean is $50/5=10$, the median is 2 and the mode is 2. A large delay can dominate a mean latency even when most requests are fast.

**Try it**  Remove 42 and recompute. Which summaries changed?

> [!success]- Worked solution · 098
> The mean becomes $8/4=2$. The middle pair is 2 and 2. The mode remains 2. Only the mean moved.

### 099 · Distributions, quartiles and histograms

A histogram counts observations in intervals called bins. Quantiles mark positions in sorted data. The first and third quartiles locate the lower and upper quarters. The interquartile range is $Q_3-Q_1$. Several interpolation conventions exist.

**Worked example** For $1,2,3,4,5,6,7,8$, take medians of the lower and upper halves. Then $Q_1=2.5$, $Q_3=6.5$ and IQR is 4. A histogram with one wide bin would hide almost all structure.

**Try it**  Using the same rule, find the median and IQR of $1,1,2,2,3,3,8,9$.

> [!success]- Worked solution · 099
> Overall median is $(2+3)/2=2.5$. The half medians are 1.5 and 5.5. IQR is $5.5-1.5=4$.

### 100 · Outliers

An outlier is unusually distant under a chosen comparison. One screening rule flags values below $Q_1-1.5\,\mathrm{IQR}$ or above $Q_3+1.5\,\mathrm{IQR}$. Flagging starts an investigation. An extreme value may be the phenomenon of interest.

**Worked example** With $Q_1=10,Q_3=14$, the IQR is 4. The fences are 4 and 20. A latency of 31 is flagged. It could reflect a measurement issue or a real slow request.

**Try it**  If 31 is a genuine delay during memory pressure, what would deleting it do to a reliability estimate?

> [!success]- Worked solution · 100
> It hides a real failure and understates tail latency. Keep the record, label the condition and report rates separately if useful.

### 101 · Covariance

Covariance averages products of deviations. Positive values mean two quantities tend to move together around their means. For paired sample data, $s_{xy}=\sum_i(x_i-\bar x)(y_i-\bar y)/(n-1)$ for $n>1$. Bars denote sample means.

**Worked example** For $x=(1,2,3)$ and $y=(2,4,6)$, means are 2 and 4. Products of deviations are 2, 0 and 2. Sample covariance is $4/2=2$. For the entire equally weighted population one would divide by 3.

**Try it**  Replace $y$ by $(6,4,2)$. What is the new sample covariance?

> [!success]- Worked solution · 101
> Products become $-2,0,-2$. Divide their sum by 2 to get $-2$. Changing units would also rescale the numerical value.

### 102 · Correlation

Pearson correlation divides covariance by the two positive standard deviations, $r=s_{xy}/(s_xs_y)$. It ranges from $-1$ to 1 and measures linear association. It is undefined for a constant variable.

**Worked example** In Lesson 101 the increasing example has sample standard deviations 1 and 2. Correlation is $2/(1\times2)=1$. Rescaling an axis by a positive constant leaves this correlation unchanged.

**Try it**  For $x=(-1,0,1)$ and $y=(1,0,1)$ find the correlation. Is there a relationship?

> [!success]- Worked solution · 102
> The mean of $x$ is zero. Products with deviations in $y$ cancel by symmetry, so covariance and correlation are zero. Nevertheless $y=x^2$ exactly. A curved relationship can escape a linear summary.

### 103 · Correlation and causation

A causal question asks what would change under an intervention. An association alone can arise from a common cause, reverse direction, selection or chance. A confounder influences both the proposed cause and the outcome.

**Worked example** Recordings with more vessel noise have fewer detected calls. Noise might change behavior. It might also mask calls and reduce detection. A third factor such as time of day could affect both.

**Try it**  How could you investigate measurement masking without changing the animals' environment?

> [!success]- Worked solution · 103
> Use labeled archived clips. Mix in recorded background noise offline at known levels and rescore the same calls. This tests detector sensitivity. It cannot establish a causal effect on animal behavior.

### 104 · Simple linear regression

Fit $y\approx a+bx$ by minimizing squared residuals. With varying inputs, $b=\sum_i(x_i-\bar x)(y_i-\bar y)/\sum_i(x_i-\bar x)^2$, then $a=\bar y-b\bar x$. Centering separates the slope from the intercept. Lesson 136 explains how to derive the equations.

**Worked example** For points $(1,2),(2,3),(3,7)$, the means are 2 and 4. The numerator is $2+0+3=5$ and the denominator is $1+0+1=2$. Thus $b=2.5$, $a=-1$.

**Try it**  Predict at $x=2$ and compute the observed-minus-predicted residual. Why is forecasting at 200 uncertain?

> [!success]- Worked solution · 104
> Prediction is $-1+2.5(2)=4$. Residual is $3-4=-1$. The observations only cover 1 through 3. A line may extrapolate poorly beyond that interval.

### 105 · Multiple regression

Several features give $\hat y=b+w_1x_1+w_2x_2+\cdots$. A coefficient describes the fitted change for a unit increase while other inputs stay fixed. Perfectly redundant columns can prevent unique coefficients.

**Worked example** For estimated runtime $\hat t=3+0.2n+0.5m$, with batch count $n=10$ and file count $m=4$, predict $3+2+2=7$ seconds. The intercept estimates overhead.

**Try it**  If $m=2n$ in every observed run, which combination of coefficients can be learned?

> [!success]- Worked solution · 105
> Substitute to obtain $b+(w_1+2w_2)n$. Only the combination $w_1+2w_2$ is identifiable from that variation. Collect runs that vary file count independently.

### 106 · Bias and sample variance

Estimator bias is $\mathbb E[\hat\theta]-\theta$. A biased estimator systematically misses its target across repeated samples. For independent observations with common mean and finite variance, dividing squared deviations from the sample mean by $n-1$ gives unbiased sample variance.

**Worked example** The deviations sum to zero, leaving $n-1$ free deviations. More precisely, $\sum(x_i-\bar x)^2=\sum(x_i-\mu)^2-n(\bar x-\mu)^2$. Taking expectations removes one population variance from $n$ of them.

**Try it**  Find sample variance of $2,4,6$. What if these are the entire equally weighted population?

> [!success]- Worked solution · 106
> Mean is 4. The squared deviations total 8, giving sample variance $8/2=4$ or population variance $8/3$. The two calculations answer different questions.

### 107 · Law of large numbers

For independent identically distributed observations with a finite expected absolute value, the sample mean approaches the population expectation as sample size grows. Individual estimates can still move away from the truth temporarily.

**Worked example** A fair coin can yield seven heads in ten flips. A large independent sample usually gives a proportion closer to one half. Sampling repeatedly from a biased source instead estimates that source more precisely.

**Try it**  Will more clips from only quiet mornings produce a reliable estimate for noisy evenings?

> [!success]- Worked solution · 107
> No. The sample mean may converge accurately for quiet mornings while remaining unrepresentative of evenings. Gather data from the conditions you want to describe.

### 108 · Central limit theorem

For independent identically distributed values with finite, positive variance, the standardized mean becomes approximately normal as the sample grows. The standard deviation of a sample mean is $\sigma/\sqrt n$, called its standard error. Independent variances add, then division by $n$ scales variance by $1/n^2$.

**Worked example** With individual standard deviation 12 and 36 independent measurements, the mean's standard error is $12/6=2$. Strong dependence or a very skewed distribution can make naive approximations unreliable.

**Try it**  How many equally informative independent observations halve that standard error?

> [!success]- Worked solution · 108
> Want $12/\sqrt n=1$, so $\sqrt n=12$ and $n=144$. Halving the error requires four times the sample size.

### 109 · Confidence intervals

A common large-sample approximate 95% interval for a mean is $\bar x\pm1.96\,s/\sqrt n$ under representative independent sampling with adequate normal approximation. Small approximately normal samples with estimated spread typically use a Student t multiplier. For proportions near boundaries or small counts prefer a method such as Wilson's interval.

**Worked example** For $\bar x=20,s=5,n=100$ the estimated standard error is 0.5. The margin is 0.98, yielding $[19.02,20.98]$. Repeated use of a valid 95% procedure covers the fixed target about 95% of the time under its assumptions.

**Try it**  Keeping the same observed spread and mean, find the approximate interval at $n=400$. Does it contain 95% of individual values?

> [!success]- Worked solution · 109
> Standard error falls to 0.25. The interval becomes $[19.51,20.49]$. It estimates the mean. Individual measurements can be much more spread out.

### 110 · Hypothesis tests

A null hypothesis describes a reference explanation. A test statistic measures departure from it. Specify the alternative and rejection rule before looking at outcomes. A p-value is the probability under the null model of an outcome at least as extreme in the specified direction or directions.

**Worked example** Suppose two detectors are equally likely to win each independent comparison, with no ties. Under that null, five wins for A in five trials has one-sided probability $(1/2)^5=1/32$. A two-sided question includes five wins for B too, giving $2/32$.

**Try it**  What is the two-sided probability of a clean sweep in six independent fair trials?

> [!success]- Worked solution · 110
> Each direction has probability $1/64$. Their sum is $2/64=0.03125$. This assumes the six trials were specified ahead of time.

### 111 · Statistical significance

Choose a threshold $\alpha$ before testing. Reject the null if the chosen rule gives $p\le\alpha$. The threshold controls long-run false rejection under correct assumptions. A p-value does not give the probability that the null is true.

**Worked example** For 20 independent tests of true nulls at 0.05 each, the probability of at least one false rejection is $1-0.95^{20}\approx0.642$. Searching many configurations and reporting only the best can mislead.

**Try it**  A Bonferroni rule divides the total target by the number of tests. What cutoff for ten tests at family level 0.05? Does $p=0.01$ pass?

> [!success]- Worked solution · 111
> The cutoff is $0.05/10=0.005$. Since 0.01 exceeds it, no. Failing to reject also does not establish the models are equivalent.

### 112 · Effect size and practical value

Report the size of a change in useful units alongside uncertainty. Absolute and relative changes have different denominators. For a rate, give the amount of exposure too.

**Worked example** False alerts fall from 2.0 to 1.5 per hour. That is 0.5 fewer per hour or a 25% reduction. Over 1,000 comparable hours this suggests about 500 fewer reviews.

**Try it**  Accuracy rises from 98% to 99%. Find the absolute gain and relative error reduction.

> [!success]- Worked solution · 112
> Accuracy improves by one percentage point. Error falls from 2% to 1%, a reduction of $(2-1)/2=50\%$. Check whether rare events still get missed.

### 113 · Experimental design

Define the unit of comparison, baseline, primary measure and stopping rule before experimenting. Randomize assignments when possible, keep a test set separate and compare methods on the same examples. An ablation removes or changes one component to estimate its contribution.

**Worked example** Compare two classifiers on the same held-out recording days. For each day compute the difference in false alarms per hour. Analyze the paired day-level differences. Training seeds measure another source of variability.

**Try it**  A new model also used a larger dataset and a different threshold. How would you isolate the architectural contribution?

> [!success]- Worked solution · 113
> Hold data, split, compute budget and threshold-selection procedure fixed. Change architecture alone and repeat across seeds. Separately test data and threshold changes. Report any interactions you investigate.

### 114 · Evaluate a classifier

True positives (TP) are correct alerts. False positives (FP) are false alerts. False negatives (FN) are missed cases. True negatives (TN) are correct rejections. Accuracy counts all correct decisions. Precision asks how many alerts were real. Recall asks how many real events were found.

**Worked example** Using Lesson 85, precision $=90/585\approx0.154$ and recall $=90/100=0.90$. The F1 score $2TP/(2TP+FP+FN)=180/685\approx0.263$ balances both through their harmonic mean. Accuracy is $(90+9405)/10000=94.95\%$.

**Try it**  An always-silent model reports no calls. What are its accuracy and recall? Which model should an observer choose?

> [!success]- Worked solution · 114
> Silence achieves $9900/10000=99\%$ accuracy but zero recall. Precision has zero denominator and needs an explicit convention. Choose by missed-event cost and review capacity. Plot recall against false alerts per hour at validation thresholds before testing.

## Lab 5 · Set a threshold using a review budget

Imagine a person can inspect at most 20 alerts per hour. A validation recording lasts 10 hours and contains 100 separate calls. Assume each event can match at most one alert.

| Threshold | True alerts | False alerts | Total alerts/hour | Recall |
|---:|---:|---:|---:|---:|
| 0.30 | 95 | 155 | 25 | 95% |
| 0.50 | 87 | 83 | 17 | 87% |
| 0.70 | 62 | 18 | 8 | 62% |

**Decision.** If the limit is on average and the goal is highest recall among feasible choices, choose 0.50. Its precision is $87/170\approx51.2\%$. If the limit applies every single hour, this table is insufficient. Inspect hourly peaks as well.

**Return to the opening problem.** The measured accuracy of 26/40 is exact for those observations. Under an independent identical Bernoulli model, the approximate standard error is $\sqrt{0.65(0.35)/40}\approx0.0754$. A rough normal interval spans $0.65\pm0.148$. Dependence between photos or a difference between the two test populations could invalidate that calculation. Correct arithmetic and a defensible sampling model are separate accomplishments.

# Volume V · Calculus and many-variable models

## I · What changes when you move one input?

### 115 · Average rates of change

A rate divides a change in output by the corresponding nonzero change in input. For a curve, the average slope from $a$ to $b$ is $(f(b)-f(a))/(b-a)$. Graphically this is the slope of a straight line through two points, called a secant.

**Worked example** For $f(x)=x^2$, the slope from 3 to 4 is $(16-9)/(4-3)=7$. From 3 to 3.1 it is $(9.61-9)/0.1=6.1$. Shorter intervals begin to reveal local behavior.

**Try it**  Compute the slope from 2 to 3 and from 2.9 to 3. What value do the slopes seem to approach from the left?

> [!success]- Worked solution · 115
> The first gives $(9-4)/1=5$. The second gives $(9-8.41)/0.1=5.9$. The slopes approach 6 as the left point nears 3.

### 116 · Limits by inspection

A limit describes what outputs approach as inputs get close to a chosen point. The function may even be undefined at the point itself. Look from both sides before claiming a two-sided limit.

**Worked example** For $h\ne0$, $((3+h)^2-9)/h=(6h+h^2)/h=6+h$. The original fraction is undefined at zero, yet the simplified values approach 6 when $h$ approaches zero.

**Try it**  Estimate $(x^2-4)/(x-2)$ as $x$ approaches 2. What is the value at exactly 2 in the original expression?

> [!success]- Worked solution · 116
> Factor the numerator as $(x-2)(x+2)$. Away from 2 the ratio is $x+2$, so the limit is 4. The original expression has no value at 2.

| Step $h$ | −0.1 | −0.01 | −0.001 | 0 | 0.001 | 0.01 | 0.1 |
|---|---:|---:|---:|---|---:|---:|---:|
| Slope near 3 | 5.9 | 5.99 | 5.999 | undefined | 6.001 | 6.01 | 6.1 |

### 117 · Formal limits without guessing

Read $\lim_{x\to a}f(x)=L$ as “the limit of f of x as x approaches a is L.” Formally, for every desired output tolerance $\varepsilon>0$, there exists an input tolerance $\delta>0$ such that $0<|x-a|<\delta$ ensures $|f(x)-L|<\varepsilon$. The allowed input distance can depend on your desired output accuracy.

**Worked example** To prove $2x+1$ approaches 7 at 3, simplify $|2x+1-7|=2|x-3|$. Choosing $\delta=\varepsilon/2$ ensures the output error is below $\varepsilon$. This works for every positive tolerance.

**Try it**  For $f(x)=5x$ near 2, what $\delta$ guarantees output error below 0.01? Generalize.

> [!success]- Worked solution · 117
> The error is $|5x-10|=5|x-2|$. Choose $\delta=0.01/5=0.002$. In general choose $\varepsilon/5$.

### 118 · Continuity

A function is continuous at $a$ if its value exists, its two-sided limit exists for an interior point and that limit equals $f(a)$. A sharp corner can still be continuous. A jump breaks continuity.

**Worked example** ReLU approaches zero on both sides of zero and has value zero there. The hard threshold that returns 0 below zero and 1 at or above zero has left limit 0 and right limit 1.

**Try it**  Is $|x|$ continuous at zero? Does it have the same slope from both sides?

> [!success]- Worked solution · 118
> Both sides approach zero, its actual value. The left slope is $-1$ and the right slope is 1. Continuity alone does not guarantee differentiability.

### 119 · Derivatives from first principles

A derivative is the limiting slope of the secant as the two points merge. Read $f'(x)$ as “f prime of x” and $dy/dx$ as “the derivative of y with respect to x.” The tangent line has this local slope.

**Worked example**

$$
f'(x)=\lim_{h\to0}\frac{f(x+h)-f(x)}{h}
$$

For $f(x)=x^2$, expand the numerator to $x^2+2xh+h^2-x^2$. For $h\ne0$ divide by $h$ to get $2x+h$. Its limit is $2x$, so $f'(3)=6$.

**Try it**  Use the same definition for $f(x)=4x-7$. What becomes of the constant?

> [!success]- Worked solution · 119
> The difference is $4(x+h)-7-(4x-7)=4h$. Divide by $h$ to get 4. The limit remains 4 because the constant canceled.

### 120 · Power, constant and sum rules

For positive whole $n$, $(x^n)'=nx^{n-1}$. In expanding $(x+h)^n$, the constant term cancels and there are $n$ ways to pick one $h$ from the factors. Terms containing at least two copies of $h$ vanish after division by $h$ and taking the limit. The rule extends to real powers on $x>0$.

**Worked example** Constants have derivative zero and fixed multipliers pass through. Differentiate a sum term by term. For $f(x)=3x^4-2x^2+5$, $f'(x)=12x^3-4x$.

**Try it**  Differentiate $x^{-1}$ for $x>0$ and $\sqrt x$ for $x>0$. Evaluate both derivatives at 4.

> [!success]- Worked solution · 120
> The slopes are $-x^{-2}$ and $\tfrac12x^{-1/2}$. At 4 they are $-1/16$ and $1/4$.

### 121 · Product and quotient rules

If both factors vary, each contributes a change. Expanding $(u+\Delta u)(v+\Delta v)-uv$ gives $v\Delta u+u\Delta v+\Delta u\Delta v$. After dividing by the input step and taking the limit, the last term vanishes. Thus $(uv)'=u'v+uv'$.

**Worked example** For $v\ne0$, applying the product rule to $u=(u/v)v$ and solving gives $(u/v)'=(u'v-uv')/v^2$. For $x/(x+1)$ this is $((x+1)-x)/(x+1)^2=1/(x+1)^2$.

**Try it**  Differentiate $x^2(x+3)$ two ways.

> [!success]- Worked solution · 121
> Product rule gives $2x(x+3)+x^2=3x^2+6x$. Expanding first gives $x^3+3x^2$, whose derivative agrees.

### 122 · Chain rule

When $y=g(u)$ and $u=f(x)$, a small change in $x$ gets scaled once by $f'$ and again by $g'$. Multiply the local sensitivities, $dy/dx=(dy/du)(du/dx)$. Evaluate the outer derivative at the actual inner value.

**Worked example** For $y=(3x+1)^2$, set $u=3x+1$. Then $dy/du=2u$ and $du/dx=3$. The overall slope is $6(3x+1)$. At $x=2$ it is 42.

**Try it**  For prediction $\hat y=wx$ and loss $L=(\hat y-y)^2$, differentiate with respect to $w$ with fixed $x,y$.

> [!success]- Worked solution · 122
> The error changes at rate $x$ with respect to $w$. Squaring has slope twice the error. Multiply to obtain $dL/dw=2(wx-y)x$. This is a one-weight backward pass.

### 123 · Exponential derivatives

The number $e$ is the positive base for which the exponential's slope at zero is 1. Since $e^{x+h}=e^xe^h$, factor $e^x$ outside the difference quotient. The remaining limit $(e^h-1)/h$ is 1. Thus $(e^x)'=e^x$.

**Worked example** Rewrite $a^x=e^{x\ln a}$ for $a>0$ and apply the chain rule to get $(a^x)'=a^x\ln a$. For $e^{-2x}$ the slope is $-2e^{-2x}$.

**Try it**  Differentiate $5e^{3x}$ and evaluate the derivative at zero.

> [!success]- Worked solution · 123
> The inner slope is 3. Multiply by $5e^{3x}$ to obtain $15e^{3x}$. At zero this is 15.

### 124 · Logarithmic derivatives

If $y=\ln x$ then $e^y=x$. Differentiate with respect to $x$ to obtain $e^y(dy/dx)=1$. Divide by $e^y=x$ to get $1/x$ for $x>0$. For a positive inner function $u$, the chain rule gives $(\ln u)'=u'/u$.

**Worked example** The loss $-\ln p$ has slope $-1/p$. At $p=0.1$ this is $-10$, at $p=0.9$ about $-1.11$. This measures sensitivity to the probability itself. The derivative with respect to an earlier score can be quite different.

**Try it**  Find the derivative of $\ln(1+x^2)$ and evaluate it at $x=1$.

> [!success]- Worked solution · 124
> The inside derivative is $2x$. Divide by $1+x^2$ to get $2x/(1+x^2)$. At 1 the value is 1.

### 125 · Trigonometric derivatives

With angles in radians, $(\sin x)'=\cos x$ and $(\cos x)'=-\sin x$. These follow from the angle addition formulas and the small-angle limits $\sin h/h\to1$ and $(\cos h-1)/h\to0$. Velocity around the unit circle points along its tangent.

**Worked example** For $s(t)=A\sin(2\pi ft)$ the slope is $2\pi f A\cos(2\pi ft)$. Increasing frequency at fixed amplitude increases the maximum slope.

**Try it**  Differentiate $\cos(3t)$ and evaluate at $t=\pi/6$.

> [!success]- Worked solution · 125
> Multiply the outer slope by 3 to get $-3\sin(3t)$. At $3t=\pi/2$ the result is $-3$.

### 126 · Higher derivatives

Differentiate a derivative to measure how the slope changes. $f''(x)$ is “f double prime.” A positive second derivative over an interval indicates increasing slope there. In motion, the first derivative of position is velocity and the second is acceleration.

**Worked example** For $f(x)=x^3$, $f'(x)=3x^2$ and $f''(x)=6x$. At zero the slope is flat, but the function continues increasing through zero.

**Try it**  For $s(t)=4t^2+3t$, find velocity and acceleration at 2 seconds if position is in meters.

> [!success]- Worked solution · 126
> $s'(t)=8t+3$ gives 19 m/s. $s''(t)=8$ gives $8$ meters per second squared.

### 127 · Minima and maxima

For a continuous function on a closed bounded interval, check endpoints and interior points where the derivative is zero or undefined. At a stationary point, a positive second derivative implies a strict local minimum and a negative one a strict local maximum. Zero is inconclusive.

**Worked example** For $f(x)=x^2-4x+7$ on $[0,5]$, $f'=2x-4=0$ at 2. Values at 0, 2 and 5 are 7, 3 and 12. The minimum is 3 and the maximum is 12.

**Try it**  Why can a search for zero derivatives miss the minimum of $|x|$ on $[-1,1]$?

> [!success]- Worked solution · 127
> The minimum is at the corner $x=0$, where the derivative is undefined. The derivative is either $-1$ or 1 elsewhere and never zero.

## Lab 6 · Make a numerical slope checker

Use points on both sides to estimate a derivative. This central difference often cancels the leading error from a one-sided estimate. Try decreasing the step $h$ over many orders of magnitude.

```cpp
#include <cmath>
#include <iomanip>
#include <iostream>
int main() {
    auto f = [](double x) { return x*x*x; };
    double x = 2;
    for (double h : {1.0, 0.1, 0.001, 1e-6, 1e-12, 1e-18}) {
        double d = (f(x+h)-f(x-h))/(2*h);
        std::cout << std::setprecision(12) << h << ' ' << d
                  << ' ' << std::abs(d-3*x*x) << '\n';
    }
}
```

The exact derivative is 12. In exact arithmetic the central estimate is $12+h^2$. At $h=0.1$ expect 12.01. At extremely small steps the machine may represent $x+h$ and $x-h$ as the same number. The computed slope then becomes zero. This is a numerical error, not evidence against the derivative.

## J · Accumulation and approximation

### 128 · Integration from rectangles

A definite integral $\int_a^b f(x)\,dx$ adds signed contributions over an interval. For a continuous function, divide the interval into strips of width $\Delta x=(b-a)/n$, add height times width and let the largest strip width approach zero. Negative values subtract area.

**Worked example** For $f(x)=x$ on $[0,2]$, two left rectangles give $(0+1)1=1$. Right rectangles give $(1+2)1=3$. The triangle's exact area is $2(2)/2=2$.

**Try it**  Use four left rectangles on the same interval. Is the estimate high or low?

> [!success]- Worked solution · 128
> Width is 0.5. Heights are $0,0.5,1,1.5$. Their sum times 0.5 gives 1.5, below 2 since the function increases.

### 129 · Indefinite and definite integrals

An antiderivative $F$ satisfies $F'=f$. The indefinite integral represents all antiderivatives on an interval, written $F(x)+C$, because every constant differentiates to zero. A definite integral gives a number for fixed endpoints.

**Worked example** For $n\ne-1$ on positive inputs, $\int x^n dx=x^{n+1}/(n+1)+C$. Differentiate to check. The exceptional case $\int 1/x\,dx=\ln|x|+C$ holds on intervals avoiding zero.

**Try it**  Find an antiderivative of $6x^2+4x$ that is 5 at zero.

> [!success]- Worked solution · 129
> Integrate termwise to get $2x^3+2x^2+C$. At zero $C=5$. Differentiation recovers $6x^2+4x$.

### 130 · Fundamental theorem of calculus

For continuous $f$, the accumulation $A(x)=\int_a^x f(t)\,dt$ has derivative $f(x)$. A small added strip contributes about $f(x)\Delta x$. Conversely, if $F'=f$, the definite integral from $a$ to $b$ is $F(b)-F(a)$.

**Worked example** $\int_1^3 2x\,dx=[x^2]_1^3=9-1=8$. A rate integrated over time gives accumulated quantity, with the time units canceling.

**Try it**  A density is $2x$ on $[0,1]$ and zero elsewhere. Verify total probability and find $P(X\le0.5)$.

> [!success]- Worked solution · 130
> Total area is $1^2-0^2=1$. The requested area is $0.5^2-0=0.25$. The density favors values near one.

### 131 · Substitution and integration by parts

Substitution reverses the chain rule. Identify an inside function $u$ and its differential $du$. Integration by parts reverses the product rule, $\int u\,dv=uv-\int v\,du$. Choose the form that simplifies the remaining calculation.

**Worked example** For $\int 2x e^{x^2}\,dx$, let $u=x^2$, so $du=2x\,dx$. The result is $e^{x^2}+C$. For $\int xe^x\,dx$ use $u=x$ and $dv=e^x dx$ to obtain $xe^x-e^x+C$.

**Try it**  Compute $\int_0^1 2x(1+x^2)^3\,dx$ by substitution.

> [!success]- Worked solution · 131
> Set $u=1+x^2$. The limits become 1 and 2. Integrate $u^3$ to obtain $(2^4-1^4)/4=15/4$. Change the bounds when changing variables.

### 132 · Numerical integration

With sampled values, approximate each pair by a straight line. The trapezoid area equals width times mean endpoint height. Sum over neighboring pairs. Curvature between samples is lost.

**Worked example** For $x^2$ on $[0,1]$ with samples at $0,0.5,1$, the heights are $0,0.25,1$. Trapezoids give $0.5(0+0.25)/2+0.5(0.25+1)/2=0.375$. Exact integration gives $1/3$.

**Try it**  A device draws 10, 14 and 12 watts at 0, 2 and 5 seconds. Estimate energy in joules.

> [!success]- Worked solution · 132
> For the first two seconds, $2(10+14)/2=24$. For the next three, $3(14+12)/2=39$. Total 63 joules. Unequal time gaps need different widths.

### 133 · Taylor approximations

A Taylor polynomial matches a function and successive derivatives at a chosen center $a$. For small $h$, $f(a+h)\approx f(a)+hf'(a)+h^2 f''(a)/2$. Higher powers use the corresponding derivatives divided by factorials. Accuracy depends on the function, order and distance from the center.

**Worked example** At zero all derivatives of $e^x$ equal one. For $x=0.1$ the quadratic estimate is $1+0.1+0.005=1.105$. The actual value is about 1.10517.

**Try it**  Approximate $\ln(1.1)$ through second order around 1. Why does the quadratic term reduce the result?

> [!success]- Worked solution · 133
> For $\ln x$, $f(1)=0$, $f'(1)=1$ and $f''(1)=-1$. The estimate is $0+0.1-0.005=0.095$. Negative curvature puts the curve below its tangent.

## K · Several inputs and outputs

### 134 · Functions of several variables

A scalar function of two variables makes a surface. Fix one variable to see a slice. A contour connects locations with equal output. A neural network's loss has many more coordinates, but slices are still useful.

**Worked example** $L(w,b)=(w-2)^2+b^2$ is smallest at $(2,0)$. The contour $L=1$ is a circle with radius one centered there. Along $b=0$ the slice is a parabola.

**Try it**  Evaluate $L$ at $(3,0),(2,1),(1,1)$. Which share a contour?

> [!success]- Worked solution · 134
> The results are 1, 1 and 2. The first two lie on the same contour. They have equal loss but require different changes to reach the minimum.

| $b$ versus $w$ | 0 | 1 | 2 | 3 | 4 |
|---|---:|---:|---:|---:|---:|
| 2 | 8 | 5 | 4 | 5 | 8 |
| 1 | 5 | 2 | 1 | 2 | 5 |
| 0 | 4 | 1 | **0** | 1 | 4 |
| −1 | 5 | 2 | 1 | 2 | 5 |
| −2 | 8 | 5 | 4 | 5 | 8 |

### 135 · Partial derivatives

Read $\partial L/\partial w$ as “the partial derivative of L with respect to w.” Vary $w$ while holding other independent inputs fixed. Any quantity computed from $w$ still changes with it.

**Worked example** With $e=wx+b-y$ and $L=e^2$, the slopes are $\partial L/\partial w=2ex$ and $\partial L/\partial b=2e$. The bias enters directly and the weight is multiplied by the input.

**Try it**  At $x=2,y=6,w=1,b=1$, find the prediction, error, loss and both slopes.

> [!success]- Worked solution · 135
> Prediction is 3, error $-3$ and loss 9. The slopes are $2(-3)(2)=-12$ and $2(-3)=-6$. Compute both at the same parameter values.

### 136 · Gradients and fitting a line

The gradient $\nabla L$ collects partial derivatives in parameter order. For differentiable functions, an unconstrained interior minimum has zero gradient. Apply that rule to $L=\sum_i(a+bx_i-y_i)^2$.

**Worked example** The partial with respect to $a$ gives $2\sum_i(a+bx_i-y_i)=0$, so $a=\bar y-b\bar x$. The $b$ partial gives $2\sum_i x_i(a+bx_i-y_i)=0$. Substitute for $a$. Since residuals sum to zero, replace $x_i$ out front by $x_i-\bar x$. Rearranging gives Lesson 104's slope.

**Try it**  For $L=(w-2)^2+b^2$ compute $\nabla L$ at $(4,-1)$.

> [!success]- Worked solution · 136
> The gradient is $[2(w-2),2b]$, so at the point it is $[4,-2]$. Moving a little in the opposite direction decreases the loss.

### 137 · Directional derivatives

For a unit direction $u$, the local change per unit distance is $D_u f=\nabla f\cdot u$. This is largest along a nonzero gradient and most negative opposite it because the dot product contains the cosine of the angle.

**Worked example** For gradient $[3,4]$, the x direction $[1,0]$ gives rate 3. The unit direction $[-3/5,-4/5]$ gives $-9/5-16/5=-5$, the fastest local decrease per unit Euclidean distance.

**Try it**  What is the rate along $[-4/5,3/5]$? Does zero guarantee a flat function for a large step?

> [!success]- Worked solution · 137
> The dot product is $-12/5+12/5=0$. Only the first-order change vanishes. Curvature can still change the value.

### 138 · Chain rule along several paths

If $z=f(u,v)$ and both $u,v$ depend on $x$, multiply sensitivities along each path and add the paths. $dz/dx=(\partial f/\partial u)(du/dx)+(\partial f/\partial v)(dv/dx)$.

**Worked example** With $u=x^2$, $v=3x$ and $z=uv$, the rate is $v(2x)+u(3)=6x^2+3x^2=9x^2$. Expanding first gives $z=3x^3$, which agrees.

**Try it**  For a residual branch $y=x+f(x)$, derive the gradient for $f(x)=x^2$ at $x=3$.

> [!success]- Worked solution · 138
> The direct path contributes 1 and the curved path contributes $2x=6$. The result is 7. Omitting the direct contribution is a common implementation mistake.

### Follow a shared input through two branches

```mermaid
flowchart TD
    X["Input x = 2"] --> U["Square u = 4"]
    X --> V["Triple v = 6"]
    U --> Z["Multiply z = 24"]
    V --> Z
```

Follow the arrows forward for values. For slopes work backward. Changing $u$ has effect $v=6$, and $u$ changes at rate $2x=4$, contributing 24. Changing $v$ has effect $u=4$, and $v$ changes at rate 3, contributing 12. Add to get 36. The compact derivative $9x^2$ gives the same number at $x=2$.

### 139 · Jacobian matrices

A vector-valued function has several output gradients. Stack them as rows of the Jacobian $J$, where $J_{ij}=\partial f_i/\partial x_j$. A map from $n$ inputs to $m$ outputs gives shape $m\times n$. For small changes $\Delta y\approx J\Delta x$.

**Worked example** For $f(x,y)=(x+y,xy)$ the rows are $[1,1]$ and $[y,x]$. At $(2,3)$ these become $[1,1]$ and $[3,2]$. Perturbing $x$ by 0.1 predicts changes 0.1 and 0.3.

**Try it**  At that point perturb both inputs by 0.1. Compare the predicted and actual product changes.

> [!success]- Worked solution · 139
> The Jacobian predicts $3(0.1)+2(0.1)=0.5$. Actual change is $2.1(3.1)-6=0.51$. The extra 0.01 comes from multiplying the two changes.

### 140 · Hessian matrices

For a scalar loss the Hessian is the Jacobian of its gradient. Entry $H_{ij}$ is a second partial derivative. Diagonal entries measure curvature along coordinates. Off-diagonal entries describe how one coordinate changes another's slope.

**Worked example** For $L=x^2+xy+2y^2$, $\nabla L=[2x+y,x+4y]$. The Hessian rows are $[2,1]$ and $[1,4]$. The mixed derivatives agree because the second partials here are continuous.

**Try it**  For $L=x^2-y^2$ find the Hessian and compare the two coordinate directions.

> [!success]- Worked solution · 140
> Rows are $[2,0]$ and $[0,-2]$. One direction curves up and the other down. The origin is a saddle even though its gradient is zero.

### 141 · Matrix calculus

Use column vectors and $y=Wx+b$. Let $g$ be the column of loss derivatives with respect to $y$. Since $y_i=\sum_j W_{ij}x_j+b_i$, each $W_{ij}$ influences just row $i$ by $x_j$. Thus $\nabla_W L=gx^\top$, $\nabla_b L=g$ and $\nabla_x L=W^\top g$.

**Worked example** For $x=[2,3]^\top$ and $g=[1,-2]^\top$, the outer product has rows $[2,3]$ and $[-4,-6]$. This matrix matches the weight shape. The input gradient sums contributions from all output rows.

**Try it**  For row batches $Y=XW$ with $X$ shaped $[8,3]$ and $W$ shaped $[3,5]$, what shapes and formulas give the two gradients from $G=\nabla_Y L$?

> [!success]- Worked solution · 141
> $G$ is $[8,5]$. $X^\top G$ gives $[3,5]$ for $W$ and $GW^\top$ gives $[8,3]$ for $X$. The product over the batch adds contributions from shared weights.

### 142 · Convexity

A function on a convex domain is convex if the straight segment between any two graph points lies on or above the function. In symbols, $f(tx+(1-t)y)\le tf(x)+(1-t)f(y)$ for $0\le t\le1$. For twice differentiable functions in one dimension, nonnegative second derivative on the interval suffices.

**Worked example** For $x^2$ between 0 and 2, the midpoint value is 1 and the average endpoint height is 2. More generally the difference between the right and left sides is $t(1-t)(x-y)^2\ge0$.

**Try it**  Use the endpoints $-1$ and 1 to show $f(x)=(x^2-1)^2$ is not convex.

> [!success]- Worked solution · 142
> Both endpoints have value zero. Their midpoint has value one, which exceeds the average height zero. A single violation disproves convexity.

## Lab 7 · Audit a whole gradient

```cpp
#include <array>
#include <cmath>
#include <iostream>
int main() {
    using Point = std::array<double,2>;
    auto loss = [](Point p) {
        double e = 2*p[0]+p[1]-6;
        return e*e;
    };
    Point p{1,1}, expected{-12,-6};
    double h = 1e-5;
    for (int j=0; j<2; ++j) {
        auto plus=p, minus=p;
        plus[j]+=h;
        minus[j]-=h;
        double slope=(loss(plus)-loss(minus))/(2*h);
        std::cout << slope << '\n';
        if (std::abs(slope-expected[j]) > 1e-6) return 1;
    }
}
```

Try changing the coefficient 2 in the loss to 3. With the same point the new error is $-2$ and gradients are $[-12,-4]$. Checking only the first component would miss the change.

# Volume VI · Optimization and information

## L · Turn derivatives into learning

### 143 · Local and global minima

A local minimum is at least as good as nearby points. A global minimum is at least as good as every allowed point. For convex functions any local minimum is global. For nonconvex functions, initial conditions and the optimization path can matter.

**Worked example** $f(x)=(x^2-1)^2$ has equally good minima at $-1$ and 1 because both give the lowest possible square, zero. Its derivative $4x(x^2-1)$ also vanishes at zero, a local maximum.

**Try it**  A training run stops changing. Give two possible explanations besides reaching the best solution.

> [!success]- Worked solution · 143
> The gradient could be zero at a saddle, or the step could be smaller than the precision of the stored parameter. Inspect gradients and actual parameter changes separately.

### 144 · Gradient descent

Choose a positive learning rate $\eta$ and update $\theta_{\text{new}}=\theta-\eta\nabla L(\theta)$. The minus sign moves against the local direction of increase. The linear approximation predicts a loss change of $-\eta\|\nabla L\|_2^2$. For large steps curvature can dominate.

**Worked example** For $L(w)=(2w-6)^2$, $L'(w)=4(2w-6)$. At $w=1$, loss is 16 and slope $-16$. With $\eta=0.1$, $w_{\text{new}}=1-0.1(-16)=2.6$. New loss is $(-0.8)^2=0.64$.

**Try it**  Take the next step. Derive the learning rates that shrink the distance to 3 for this particular quadratic.

> [!success]- Worked solution · 144
> At 2.6 the slope is $-3.2$, so $w$ becomes 2.92. In general $w_{\text{new}}-3=(1-8\eta)(w-3)$. Shrinkage requires $|1-8\eta|<1$, hence $0<\eta<0.25$. This bound belongs to this loss only.

### 145 · Stochastic and minibatch gradient descent

A full update averages all example gradients. Stochastic gradient descent uses sampled examples. A minibatch averages several. Uniform sampling gives an unbiased estimate of the dataset mean gradient at the current parameters. Larger batches often reduce noise but use more memory.

**Worked example** If three example gradients are $-6,2,7$, their full mean is 1. The first two alone give $-2$. One minibatch can point opposite the full gradient.

**Try it**  Two microbatches contain 2 and 6 valid targets, with average gradients 4 and 8. Find their combined mean.

> [!success]- Worked solution · 145
> Weight by valid counts to get $(2(4)+6(8))/8=7$. A plain mean of means would give 6. This matters when padding or ignoring prompt labels.

### 146 · Momentum

An exponentially weighted average retains part of the previous direction. One convention is $m_t=\beta m_{t-1}+(1-\beta)g_t$ and $w_t=w_{t-1}-\eta m_t$. Unrolling gives weights proportional to $1,\beta,\beta^2,\ldots$ for successively older gradients. Some libraries use a different scaling convention.

**Worked example** For $\beta=0.9$, $m_0=0$ and gradients 4 then 4, $m_1=0.4$ and $m_2=0.36+0.4=0.76$. Repeated evidence accumulates while a single fluctuation is damped.

**Try it**  If the next gradient is $-4$, what is $m_3$? Which way would the weight move?

> [!success]- Worked solution · 146
> $m_3=0.9(0.76)-0.4=0.284$. The weight still decreases for a positive learning rate because past gradients outweigh the new reversal.

### 147 · Adaptive step sizes

Gradient magnitudes can differ across parameters. A simple RMSProp-style update tracks $v_t=\rho v_{t-1}+(1-\rho)g_t^2$ separately for each weight and divides $g_t$ by $\sqrt{v_t}+\epsilon$. A small positive $\epsilon$ helps avoid division by zero.

**Worked example** If two components have gradients 2 and 20 but estimated root mean squares 4 and 40, both normalized components are about 0.5. They receive similar steps despite different raw magnitudes.

**Try it**  If $v_{t-1}=4$, $\rho=0.75$ and $g_t=4$, calculate $v_t$ and the normalized gradient ignoring epsilon.

> [!success]- Worked solution · 147
> $0.75(4)+0.25(16)=7$. The normalized gradient is $4/\sqrt7\approx1.512$. It need not be bounded by one.

### A notation bridge · Time steps and subscripts

In the optimizer equations, $t$ labels an update, $t-1$ means the preceding update and $g_t$ is the current slope. An expression like $\beta_1^t$ is the first smoothing constant raised to power $t$. The subscript selects the constant and the superscript tells you how often it is multiplied. For $\beta_1=0.9$ and $t=2$, $1-\beta_1^t=1-0.81=0.19$. The hat on $\hat m_t$ marks the corrected estimate.

### 148 · Adam and AdamW

Adam combines a moving mean of gradients with a moving mean of squared gradients. With zero initialization, constant input $g$ gives $m_t=(1-\beta_1^t)g$ by the geometric sum. Divide by the missing weight to correct early bias. Do the same for squared gradients.

**Worked example**

$$
\begin{aligned}m_t&=\beta_1m_{t-1}+(1-\beta_1)g_t\\v_t&=\beta_2v_{t-1}+(1-\beta_2)g_t^2\\\hat m_t&=m_t/(1-\beta_1^t)\\\hat v_t&=v_t/(1-\beta_2^t)\\w_t&=(1-\eta\lambda)w_{t-1}-\eta\frac{\hat m_t}{\sqrt{\hat v_t}+\epsilon}\end{aligned}
$$

The final line is AdamW. Weight decay $\lambda$ acts separately from gradient scaling. With $g_1=2$, $\beta_1=0.9,\beta_2=0.95$, both raw moments equal 0.2. Corrected values are 2 and 4.

**Try it**  Using those moments with $w_0=3,\eta=0.01,\lambda=0.1$, find $w_1$ ignoring epsilon. What state must a training checkpoint retain?

> [!success]- Worked solution · 148
> The decayed weight is $0.999(3)=2.997$. The adaptive term is $0.01(2)/2=0.01$. Result 2.987. Keep weights, both moments, step and configuration, plus relevant sampler, scheduler and random state.

### 149 · Constrained optimization

A constraint limits allowed solutions. Projected gradient descent takes a step and moves back to the nearest allowed point. With a smooth equality constraint $g(x)=0$ and nonzero constraint gradient, a regular constrained optimum satisfies $\nabla f=\lambda\nabla g$. This is the Lagrange multiplier condition.

**Worked example** Minimize $x^2+y^2$ with $x+y=1$. The conditions are $2x=\lambda$ and $2y=\lambda$, so $x=y=1/2$. Substitution gives $2(x-1/2)^2+1/2$, proving the minimum.

**Try it**  For $0\le w\le1$, a proposed update gives $w=1.4$. Project it. Where does $(w-2)^2$ attain its constrained minimum?

> [!success]- Worked solution · 149
> The nearest feasible value is 1. The loss decreases up to 2, so over the allowed interval the minimum is at 1, where the unconstrained derivative is still $-2$.

### 150 · Automatic differentiation

A computation graph records intermediate operations and dependencies. Forward mode propagates changes from an input. Reverse mode starts at an output and sends sensitivities backward. For one scalar loss and many weights, reverse mode can find all parameter gradients in a single backward traversal.

**Worked example** Let $u=ab$ and $L=u+a$. At $a=2,b=3$, $u=6,L=8$. Start with $\partial L/\partial L=1$. Addition sends 1 to both $u$ and $a$. Multiplication sends another 3 to $a$ and 2 to $b$. Totals are 4 and 2.

**Try it**  What goes wrong if a program assigns rather than adds each new contribution? Check by expanding $L=a(b+1)$.

> [!success]- Worked solution · 150
> One contribution to $a$ overwrites the other, giving either 1 or 3. The expanded formula has slope $b+1=4$. A shared parameter needs contributions from every path.

### 151 · Backpropagation through a hidden unit

A backward pass applies reverse differentiation to the network. Use $u=wx+b$, $h=\max(0,u)$, $\hat y=vh$ and $L=(\hat y-y)^2/2$. The factor one half cancels the 2 from differentiating a square. Keep all original weights fixed until every derivative is known.

**Worked example** Take $x=2,y=1,w=1,b=0,v=3$. Then $u=h=2$, $\hat y=6$, error 5 and loss 12.5. The output sensitivity is 5. The gradient for $v$ is $5h=10$. Send $5v=15$ to $h$. ReLU passes this through since $u>0$. The gradients for $w,b$ are $15x=30$ and 15.

**Try it**  Take one simultaneous step with $\eta=0.01$. Recompute the loss. What would a negative $u$ do to the hidden gradient?

> [!success]- Worked solution · 151
> $w=0.7,b=-0.15,v=2.9$. The new hidden value is $1.4-0.15=1.25$. Prediction is 3.625 and loss is $2.625^2/2=3.4453125$. For negative $u$, the ReLU slope is zero and blocks that path. At exactly zero a software convention is required.

## Lab 8 · Train a line and inspect the result

The training pairs are $(-1,-1),(0,1),(1,3)$. Fit two weights from zero. Before running, infer the answer from the points.

```cpp
#include <array>
#include <cmath>
#include <iostream>
int main() {
    std::array<double,3> x{-1,0,1}, y{-1,1,3};
    double w=0, b=0;
    for (int step=0; step<150; ++step) {
        double dw=0, db=0, loss=0;
        for (int i=0; i<3; ++i) {
            double error=w*x[i]+b-y[i];
            loss+=error*error/3;
            dw+=2*error*x[i]/3;
            db+=2*error/3;
        }
        if (step%30==0) std::cout << step << ' ' << loss << '\n';
        w-=0.1*dw;
        b-=0.1*db;
    }
    std::cout << w << ' ' << b << ' ' << w*2+b << '\n';
    return std::abs(w-2)>1e-6 || std::abs(b-1)>1e-6;
}
```

The first loss is $(1+1+9)/3=11/3$. The fitted slope and intercept approach 2 and 1. The unseen input 2 gives about 5. Change one target and predict whether the best line can still hit all three. A nonzero final loss can be the correct result for the model family.

## M · Measuring surprise and communication

### 152 · Measuring information

If one yes-or-no answer halves a collection of equally likely alternatives, $k$ such answers distinguish $2^k$ possibilities. Therefore identifying one of $N$ equally likely choices takes $\log_2 N$ bits of information. Fixed-length binary storage needs the next whole number of bits if necessary.

**Worked example** Eight equally likely choices carry three bits. A vocabulary of 257 equally likely choices carries about 8.006 bits per choice, while every fixed-width ID requires at least nine bits.

**Try it**  How many fixed bits distinguish 1,000 choices? How many codes are unused?

> [!success]- Worked solution · 152
> $2^9=512$ is too small. $2^{10}=1024$ suffices and leaves 24 codes. An implementation may still use a 16-bit container for convenience.

### 153 · Surprisal

Information from observing an event assigned probability $p$ is $-\log_2 p$ bits. Rare events bring more surprise. For independent events, probabilities multiply and their surprises add. Using natural logarithms changes the unit to nats.

**Worked example** A probability of $1/8$ gives three bits. Two independent such events have probability $1/64$ and surprise six bits. A certain event contributes zero bits.

**Try it**  Compare the penalty for probability 0.5 with 0.125. What if an event assigned zero probability actually occurs?

> [!success]- Worked solution · 153
> The penalties are one and three bits. As $p$ approaches zero from above, surprise grows without bound. Zero assigned to an observed outcome gives infinite log loss.

### 154 · Entropy

Entropy is expected surprisal under the true distribution, $H(X)=-\sum_x p(x)\log_2 p(x)$. Treat a zero-probability term as zero by its limit. An uncertain source has larger entropy than a predictable source with the same possible outcomes.

**Worked example** A fair coin gives $2(0.5)(1)=1$ bit. For probabilities $[1/2,1/4,1/4]$, entropy is $(1/2)(1)+(1/4)(2)+(1/4)(2)=1.5$ bits.

**Try it**  Find the entropy of a guaranteed result and of four equally likely results.

> [!success]- Worked solution · 154
> The guaranteed event contributes $-\log_2 1=0$. Four equal choices each carry two bits, so their weighted average is two bits.

### 155 · Conditional entropy

$H(Y\mid X)$ averages the remaining uncertainty about $Y$ after observing $X$. Compute the entropy inside each group, then weight it by that group's probability. Extra information cannot increase this average in the true distribution, although some groups can be more uncertain.

**Worked example** Half the time a context makes the next symbol certain. Half the time two symbols remain equally likely. The conditional entropy is $0.5(0)+0.5(1)=0.5$ bit.

**Try it**  What if the uncertain group occupies only 20% and contains four equally likely symbols?

> [!success]- Worked solution · 155
> Its entropy is 2 bits. The rest contributes zero, so $H(Y\mid X)=0.2(2)=0.4$ bit.

### 156 · Joint entropy

The chain rule for probabilities $p(x,y)=p(x)p(y\mid x)$ becomes addition after taking negative logs. Averaging gives $H(X,Y)=H(X)+H(Y\mid X)$. In sequence modeling this extends to a succession of conditional predictions.

**Worked example** If $X$ is a fair bit and $Y$ copies it exactly, knowing $X$ leaves zero uncertainty in $Y$. The pair carries one bit. Independent fair bits carry two.

**Try it**  If $H(X)=2$ and $H(Y\mid X)=0.75$, what is the joint entropy? If $H(Y)=1.5$, what is $H(X\mid Y)$?

> [!success]- Worked solution · 156
> The joint entropy is 2.75 bits. Reverse the order and subtract 1.5 to obtain 1.25 bits.

### 157 · Cross-entropy and softmax

Cross-entropy scores probabilities $q$ supplied by a model against observations from $p$. In nats, $H(p,q)=-\sum_i p_i\ln q_i$. For one observed class $c$, the target vector has a single 1 and the loss reduces to $-\ln q_c$. Softmax converts scores using $q_i=e^{z_i}/\sum_j e^{z_j}$.

**Worked example** With logits $[\ln2,0,0]$, probabilities are $[0.5,0.25,0.25]$. Correct class 1 costs 0.693 nats. Write the loss as $-z_c+\ln\sum_j e^{z_j}$. The first derivative contributes $-1$ for the correct index only. The second contributes $q_i$. The logit gradient is probability minus target.

**Try it**  If the second class is correct, find the loss and all three gradient entries. Why do they sum to zero?

> [!success]- Worked solution · 157
> Loss is $-\ln0.25\approx1.3863$. Gradient is $[0.5,-0.75,0.25]$. Both probability and target sum to one, so the difference sums to zero. Adding a constant to every logit leaves softmax unchanged.

### 158 · KL divergence

Kullback–Leibler divergence $D_{\mathrm{KL}}(p\|q)=\sum_i p_i\ln(p_i/q_i)$ measures excess expected log loss compared with using $p$ itself. Expand the log ratio to obtain $H(p,q)-H(p)$. It is nonnegative but generally asymmetric.

**Worked example** For $p=[0.5,0.5]$ and $q=[0.75,0.25]$, the divergence is $0.5\ln(2/3)+0.5\ln2=0.5\ln(4/3)\approx0.1438$ nats. Distillation can use a teacher's predictions as $p$.

**Try it**  What happens if $q=p$? What happens if $q_i=0$ where $p_i>0$?

> [!success]- Worked solution · 158
> Every positive-probability ratio becomes one and its logarithm zero. A zero denominator with positive target mass gives infinite divergence.

### 159 · Mutual information

$I(X;Y)=H(Y)-H(Y\mid X)$ measures the average uncertainty about $Y$ removed by observing $X$. It is symmetric and also equals the KL divergence of the joint distribution from the product of the marginals. It can detect nonlinear dependence.

**Worked example** A call category has entropy 1.5 bits. Given recording site, entropy falls to 1.1 bits. The estimated difference is 0.4 bit. This could reflect ecology, equipment or sampling rather than communicative meaning.

**Try it**  How much mutual information do two independent fair bits have? What if one perfectly copies the other?

> [!success]- Worked solution · 159
> For independent bits the uncertainty remains one, giving zero. A copy leaves zero uncertainty, giving one bit. Finite-sample estimates need controls because chance patterns can inflate them.

### 160 · Perplexity

Exponentiating mean log loss in nats gives perplexity. For bits use two raised to mean loss. With assigned probabilities $q_1,\ldots,q_n$, perplexity is $(\prod_i q_i)^{-1/n}$, the reciprocal geometric mean. Lower is better under matched evaluation conditions.

**Worked example** Two correct probabilities 0.5 and 0.125 multiply to $1/16$. Take the square root to get $1/4$, then invert to obtain perplexity 4.

**Try it**  Compare losses 0.7 and 0.5 nats per token on the same text with the same tokenizer. What if one tokenizer uses whole words and the other bytes?

> [!success]- Worked solution · 160
> Perplexities are $e^{0.7}\approx2.014$ and $e^{0.5}\approx1.649$. If units differ, compare total negative log likelihood divided by $\ln2$ and by original byte count, using consistent boundaries.

### 161 · Compression

A prefix code assigns bit strings so no complete code starts another. That makes decoding unambiguous without spaces. Common symbols can receive shorter strings. Average length is the weighted mean of code lengths.

**Worked example** For probabilities $[1/2,1/4,1/4]$, assign A the code `0`, B `10` and C `11`. Expected length is $0.5(1)+0.25(2)+0.25(2)=1.5$ bits, matching entropy in this special case.

**Try it**  Decode `010110`. Compare fixed two-bit storage with this variable-length code for the resulting message.

> [!success]- Worked solution · 161
> Read `0`, `10`, `11`, `0` to obtain ABCA. The code used 6 bits instead of $4(2)=8$ before any overhead for a codebook.

### 162 · Noise and channels

A channel describes probabilities of observations given an input. For a binary symmetric channel a bit flips independently with probability $p$. With a fair input, the output is fair and mutual information is $1-H_2(p)$ bits, where $H_2(p)=-p\log_2p-(1-p)\log_2(1-p)$.

**Worked example** At $p=0$ the bit arrives intact. At $p=0.5$ the output is independent of the input. At $p=1$ it is always reversed, so knowledge of the rule permits exact recovery.

**Try it**  Send one bit three times through independent flips with $p=0.1$. Find the majority-vote error probability.

> [!success]- Worked solution · 162
> Failure means two or three flips. It occurs with probability $3(0.1)^2(0.9)+(0.1)^3=0.028$. Reliability improved at the cost of three channel uses. Correlated noise changes the calculation.

## Lab 9 · Score a sequence without multiplying tiny numbers

```cpp
#include <array>
#include <cmath>
#include <iostream>
int main() {
    std::array<double,2> probabilities{0.5,0.125};
    double nats=0;
    for (double p : probabilities) {
        if (!(p>0 && p<=1)) return 1;
        nats -= std::log(p);
    }
    double mean=nats/probabilities.size();
    std::cout << mean << ' ' << mean/std::log(2.0)
              << ' ' << std::exp(mean) << '\n';
}
```

Expected output is approximately `1.38629 2 4`. The first two numbers express the same average surprise in different units. The third is perplexity.

**Bridge to language modeling.** For each prefix, calculate logits, normalize them, select the probability assigned to the actual next token and add its negative log. Backpropagation adjusts all the weights that affected those scores. During real training prefer a numerically stable fused log-softmax or cross-entropy routine over forming very small probabilities first.

# Volume VII · Signals, scientific computing and research

## N · Hear a signal as numbers

### 163 · Imaginary and complex numbers

Real squares cannot be negative. Introduce $i$ with $i^2=-1$. A complex number $z=a+bi$ has real part $a$ and imaginary part $b$. Plot it as the point $(a,b)$. Engineering texts sometimes use $j$ for the imaginary unit.

**Worked example** Multiplying $a+bi$ by $i$ gives $-b+ai$. The point $(a,b)$ becomes $(-b,a)$, the quarter turn from Lesson 54. Repeating four times brings you back.

**Try it**  Compute $i^3,i^4,i^{17}$ and solve $x^2=-9$.

> [!success]- Worked solution · 163
> $i^3=-i$, $i^4=1$ and $i^{17}=(i^4)^4i=i$. Both $3i$ and $-3i$ square to $-9$.

### 164 · Complex arithmetic and conjugates

Add real and imaginary parts separately. Multiply by distributing and substituting $i^2=-1$. The conjugate $\bar z=a-bi$ reflects the point across the real axis. Since $z\bar z=a^2+b^2$, the magnitude $|z|$ is $\sqrt{a^2+b^2}$.

**Worked example** $(2+i)(3-2i)=6-4i+3i-2i^2=8-i$. To divide by $1+i$, multiply numerator and denominator by $1-i$. Thus $1/(1+i)=(1-i)/2$.

**Try it**  Find the magnitude and squared magnitude of $3-4i$. Why is the second always real?

> [!success]- Worked solution · 164
> The magnitude is 5. Multiplying by the conjugate gives $3^2+4^2=25$. The two imaginary cross terms cancel. Spectral power calculations use this fact.

### 165 · Polar representation

A nonzero complex number has magnitude $r$ and an angle $\theta$, its phase. Write $z=r(\cos\theta+i\sin\theta)$. Recover the angle with `atan2(b,a)`, which distinguishes quadrants. Angles differing by whole turns represent the same direction.

**Worked example** For $1+i$, $r=\sqrt2$ and $\theta=\pi/4$. For $-1-i$ the ratio $b/a$ is still one, but the angle is $-3\pi/4$ modulo $2\pi$.

**Try it**  Give polar coordinates for $-2i$. What is the phase of zero?

> [!success]- Worked solution · 165
> The length is 2 and a valid angle is $-\pi/2$. Zero has no direction, so its phase is undefined even if software returns a conventional value.

### 166 · Euler's formula

$e^{i\theta}=\cos\theta+i\sin\theta$ represents a unit rotation. One derivation substitutes $i\theta$ into the convergent exponential series. Even powers group into $1-\theta^2/2!+\cdots$, the cosine series. Odd powers group into $i(\theta-\theta^3/3!+\cdots)$, the sine series.

**Worked example** Multiplication adds angles because $e^{i\alpha}e^{i\beta}=e^{i(\alpha+\beta)}$. At $\theta=\pi$, $e^{i\pi}=-1$. Averaging the rotations in opposite directions cancels the imaginary parts and gives $\cos\theta=(e^{i\theta}+e^{-i\theta})/2$.

**Try it**  Compute $2e^{i\pi/2}\times3e^{i\pi/2}$.

> [!success]- Worked solution · 166
> Multiply radii to get 6 and add the angles to get $\pi$. The product is $6e^{i\pi}=-6$. Direct multiplication $(2i)(3i)$ agrees.

### 167 · Sinusoids as sampled sequences

For sample rate $f_s$, index $n$ occurs at $t=n/f_s$. A sampled tone is $x[n]=A\sin(2\pi f n/f_s+\phi)$. Square brackets indicate a discrete index. A recording can contain many tones at once.

**Worked example** At $f_s=8$ samples per second, a 2 Hz sine starting at zero advances $\pi/2$ per sample. The values repeat $0,1,0,-1$. These are small numbers for hand calculation.

**Try it**  Find the first four samples of a unit cosine at the same frequency and rate.

> [!success]- Worked solution · 167
> Evaluate cosine at $0,\pi/2,\pi,3\pi/2$ to get $1,0,-1,0$. It has the same frequency as the sine but a different phase.

### 168 · Frequency, amplitude and phase together

Signals add sample by sample. Equal frequencies with matching phase reinforce each other. A phase difference of $\pi$ reverses the sign. A time delay $\tau$ shifts the phase of a tone by $-2\pi f\tau$.

**Worked example** A 100 Hz tone has a 10 ms period. Delaying it by 5 ms shifts phase by $-\pi$. Adding equal original and delayed tones gives zero in exact arithmetic.

**Try it**  A 200 Hz tone undergoes the same 5 ms delay. What happens if you add the two copies?

> [!success]- Worked solution · 168
> The phase change is $-2\pi(200)(0.005)=-2\pi$, one full turn. They reinforce, doubling amplitude. One delay affects different frequencies differently.

### 169 · Sampling theory

Sampling records an analog waveform at regular instants. More samples per second allow a wider representable frequency range. More bits per sample provide finer amplitude levels. These are different limits. An ideal band-limited signal with highest frequency $B$ can be reconstructed from uniform samples at a rate strictly above $2B$ under the sampling theorem's assumptions.

**Worked example** At 48 kHz there are 48 samples per cycle of a 1 kHz tone. A 16-bit sample has $2^{16}=65,536$ possible codes. Saving more bits cannot recover frequencies removed by the original hardware.

**Try it**  How many samples represent 250 ms of mono audio at 16 kHz? What is their duration if played at 8 kHz without resampling?

> [!success]- Worked solution · 169
> $0.25(16000)=4000$ samples. Their new playback duration is $4000/8000=0.5$ seconds. Playback frequency also halves.

### 170 · Aliasing and the Nyquist frequency

The Nyquist frequency is $f_s/2$. Frequencies separated by integer multiples of $f_s$ produce identical complex samples because the extra angle at integer $n$ is a whole number of turns. For real cosines, positive and negative frequencies give the same samples.

**Worked example** At 8 kHz, a 5 kHz cosine aliases to 3 kHz because $5000-8000=-3000$. Use an anti-aliasing low-pass filter before reducing the sampling rate. Once frequencies overlap, samples alone generally cannot separate them.

**Try it**  A 48 kHz recording is reduced to 16 kHz without filtering. Where can a 10 kHz cosine appear?

> [!success]- Worked solution · 170
> Subtract 16 kHz to obtain $-6$ kHz. The cosine appears at 6 kHz. Filter out frequencies above the new 8 kHz limit with room for a transition band before downsampling.

### 171 · Convolution

A finite linear filter combines shifted signal values using a kernel $h$. For discrete convolution, $y[n]=\sum_k h[k]x[n-k]$. This reverses the offset of the input relative to the kernel. Many neural-network convolution layers actually implement cross-correlation with unflipped learned kernels.

**Worked example** For $h=[0.5,0.5]$, $y[n]=(x[n]+x[n-1])/2$. With $x=[2,4,8]$ and zero outside the signal, the first three outputs are $1,3,6$. The full convolution includes a fourth output 4.

**Try it**  Apply $h=[1,-1]$ to the same input and report the first three outputs. What happens to a constant interior segment?

> [!success]- Worked solution · 171
> Subtract each previous sample from the current one to get $2,2,4$. Equal neighbors cancel. Boundary conventions affect the ends.

### 172 · Fourier series

A periodic signal can be described by sine and cosine components at multiples of a fundamental frequency $f_0=1/T$. Those multiples are harmonics. For well-behaved periodic signals, projecting over a complete period isolates coefficients because distinct harmonics are orthogonal.

**Worked example** For $x(t)=2+3\cos(2\pi 5t)+\sin(2\pi 10t)$, the constant or DC component is 2. The fundamental is 5 Hz and the second harmonic is 10 Hz. The average over a full 0.2-second period is 2.

**Try it**  What time shift returns both components to their starting phases? Why does a half-period shift fail?

> [!success]- Worked solution · 172
> At 0.2 seconds the tones complete one and two cycles. A 0.1-second shift completes only half of the 5 Hz component's cycle and reverses its sign.

### 173 · Fourier transform

For an integrable continuous signal a common convention is $X(f)=\int_{-\infty}^{\infty}x(t)e^{-i2\pi ft}\,dt$. Read this as comparing the whole signal with a rotating reference at frequency $f$. Magnitude indicates strength in this representation and angle gives phase.

**Worked example** At $f=0$ the rotating factor is one. A rectangular pulse of amplitude 3 lasting 2 seconds has $X(0)=6$. Delaying a signal by $\tau$ multiplies the transform by $e^{-i2\pi f\tau}$, as you can see by substituting $u=t-\tau$.

**Try it**  Does a pure delay change transform magnitude? Can a magnitude-only feature always recover timing?

> [!success]- Worked solution · 173
> The multiplier has magnitude one, so magnitude is unchanged. Different delays can have identical magnitudes. A time-localized representation helps preserve when events occur.

### 174 · Discrete Fourier transform

For $N$ samples the DFT computes $X[k]=\sum_{n=0}^{N-1}x[n]e^{-i2\pi kn/N}$. Each bin compares the vector with a different sampled oscillation. The inverse uses a positive angle and divides by $N$ under this convention. Bin spacing is $f_s/N$.

**Worked example** For $[1,0,-1,0]$, only entries 0 and 2 contribute. $X[k]=1-e^{-i\pi k}=1-(-1)^k$. The four coefficients are $[0,2,0,2]$. The two peaks represent opposite frequency directions of one real cosine.

**Try it**  At $f_s=8000$ and $N=400$, find bin spacing and the index of a 1 kHz tone aligned to the grid.

> [!success]- Worked solution · 174
> Spacing is $8000/400=20$ Hz. The positive-frequency bin is $1000/20=50$. For real input the conjugate partner is at $400-50=350$.

### 175 · Fast Fourier transform

An FFT is an efficient algorithm for the same DFT. In radix two, separate even and odd input indices. Compute their half-length transforms $E$ and $O$. For $k<N/2$ combine $X[k]=E[k]+W^k O[k]$ and $X[k+N/2]=E[k]-W^k O[k]$, where $W=e^{-i2\pi/N}$.

**Worked example** For $[1,0,-1,0]$, the even samples are $[1,-1]$ with DFT $[0,2]$. The odd samples vanish. Combining gives $[0,2,0,2]$. Repeated halving creates $\log_2 N$ stages with work proportional to $N$ in each for power-of-two lengths.

**Try it**  For $N=1024$ compare the growth terms $N^2$ and $N\log_2N$. Is their ratio a guaranteed speedup?

> [!success]- Worked solution · 175
> They are 1,048,576 and 10,240. The ratio is 102.4. Actual speed depends on constants, memory movement, implementation and hardware.

### 176 · Short-time Fourier transform

An STFT computes a DFT for each short, often overlapping frame. Multiply by a window to taper edges and reduce leakage from abrupt boundaries. A Hann window uses $0.5-0.5\cos(2\pi n/(N-1))$ for $N>1$. Hop length $H$ is the number of samples between frame starts.

**Worked example** At 16 kHz with length 400 and hop 160, each window spans 25 ms, starts are 10 ms apart and unpadded bin spacing is 40 Hz. With $S\ge N$ samples and no edge padding, frame count is $1+\lfloor(S-N)/H\rfloor$. The floor symbol rounds down.

**Try it**  How many complete frames and distinct nonnegative-frequency bins come from one second with those settings and a 400-point DFT?

> [!success]- Worked solution · 176
> $1+\lfloor15600/160\rfloor=98$ frames. A real even-length DFT has $400/2+1=201$ nonnegative bins including DC and the Nyquist bin.

### 177 · Filtering and frequency response

A low-pass filter keeps lower frequencies, a high-pass filter keeps higher ones and a band-pass selects a range. For a simple finite kernel evaluate its DFT-like sum $H(\omega)=\sum_k h[k]e^{-i\omega k}$ to see how it scales a sinusoid at angular frequency $\omega$ radians per sample.

**Worked example** For the two-point average $H(\omega)=(1+e^{-i\omega})/2$. At zero it equals 1, so constants survive. At $\pi$ it equals zero, so an alternating $+1,-1$ sequence cancels in the interior.

**Try it**  Evaluate $H(0)$ and $H(\pi)$ for the difference kernel $[1,-1]$.

> [!success]- Worked solution · 177
> $H(\omega)=1-e^{-i\omega}$. At zero the answer is 0, at $\pi$ it is 2. High-frequency noise can be amplified by differencing.

### 178 · Spectrogram mathematics

A power spectrogram stores $|X_m[k]|^2$ at frame $m$ and frequency bin $k$. To express a power ratio in decibels use $10\log_{10}(P/P_{\rm ref})$. For amplitude ratios at matched conditions use $20\log_{10}(A/A_{\rm ref})$ since power scales with squared amplitude. Use a positive floor before taking a logarithm.

**Worked example** A tenfold power increase gives 10 dB. Doubling amplitude multiplies power by four, giving $10\log_{10}4\approx6.02$ dB. Absolute physical level requires calibration. A relative display alone cannot supply it.

**Try it**  One bin has power 0.01 relative to a reference of 1. What value should be plotted? What does normalizing every clip by its own peak remove?

> [!success]- Worked solution · 178
> $10\log_{10}0.01=-20$ dB. Per-clip normalization retains ratios within a clip but discards differences in overall peak level between clips.

### Reading a tiny spectrogram

Here are invented power levels relative to a common reference. Each column is a time frame. More negative means weaker.

| Frequency | 0 ms | 10 ms | 20 ms | 30 ms |
|---|---:|---:|---:|---:|
| 3 kHz | −50 | −50 | −35 | **−4** |
| 2 kHz | −42 | −21 | **−5** | −27 |
| 1 kHz | **−6** | **−4** | −32 | −42 |

The strongest displayed band moves upward from 1 to 3 kHz. This supports a description of the observed pattern. Neither species identity nor communicative intent follows from this table.

### 179 · Wavelets and multiple resolutions

Wavelets compare a signal with shifted and stretched copies of a short pattern. The Haar transform is a useful first example. Replace a pair $(a,b)$ by an average-like coefficient $(a+b)/\sqrt2$ and a detail coefficient $(a-b)/\sqrt2$. Recursively transform the averages to inspect longer scales.

**Worked example** For $[4,4,2,0]$ the first-level averages are $[4\sqrt2,\sqrt2]$ and details $[0,\sqrt2]$. The first pair has no local change. The factor $\sqrt2$ preserves squared energy.

**Try it**  Reconstruct the second pair from its average-like value $c=\sqrt2$ and detail $d=\sqrt2$. Check energy.

> [!success]- Worked solution · 179
> Use $a=(c+d)/\sqrt2=2$ and $b=(c-d)/\sqrt2=0$. Input squared energy is 4. Coefficient energy is $2+2=4$.

## Lab 10 · Build a tone detector from the DFT definition

No audio library is required. Generate a 1,000 Hz cosine and compare it with each nonnegative frequency bin. The code deliberately uses the direct formula so you can inspect every multiplication.

```cpp
#include <cmath>
#include <complex>
#include <iostream>
#include <numbers>
int main() {
    constexpr int N=400, rate=8000;
    constexpr double tau=2*std::numbers::pi;
    double peak=-1;
    int bin=-1;
    for (int k=0;k<=N/2;++k) {
        std::complex<double> sum{};
        for (int n=0;n<N;++n) {
            double x=std::cos(tau*1000*n/rate);
            sum+=x*std::polar(1.0,-tau*k*n/N);
        }
        if (std::abs(sum)>peak) {
            peak=std::abs(sum);
            bin=k;
        }
    }
    std::cout << bin << ' ' << double(bin)*rate/N << ' ' << peak << '\n';
    return bin!=50;
}
```

Expect `50 1000 200` up to rounding. The positive-frequency half of a unit cosine contributes $N/2=200$ here. Change 1000 to 1010 and remove the final bin assertion for that experiment. The new frequency falls between two bins. Inspect neighboring magnitudes. Extending the observation duration can improve frequency discrimination. Padding with zeros alone gives a denser display of the same observation.

**For marine recordings.** These settings are for arithmetic practice. Inspect the actual hydrophone bandwidth, sample rate, calibration and intended call type before selecting filters. A low sample rate can exclude high-frequency components. Keep raw recordings and compare preprocessing choices on independently labeled events.

## O · Tools for scientific computing

### 180 · Proofs and counterexamples

A direct proof starts from assumptions and uses valid steps to reach a claim. A contrapositive proves “if B is false then A is false” for a claim $A\Rightarrow B$. Induction proves a base case and a step from one integer to the next. A counterexample disproves a universal claim.

**Worked example** Prove $1+\cdots+n=n(n+1)/2$ for positive integers. It holds for 1. Assuming it at $n$, add $n+1$ to obtain $n(n+1)/2+(n+1)=(n+1)(n+2)/2$. That is the next case.

**Try it**  Prove that the sum of two odd integers is even. Disprove “a larger model always has smaller test error” as a logical necessity.

> [!success]- Worked solution · 180
> Write the integers as $2a+1,2b+1$. Their sum is $2(a+b+1)$. For the second claim, a larger model can copy a smaller model's predictions using inactive extra units. Identical errors already contradict strict improvement.

### 181 · Discrete mathematics and recurrences

Discrete mathematics studies separate objects, arrangements and steps. A recurrence gives a quantity using earlier values. State the starting case so the rule has a definite result. Invariants are properties that remain true throughout an algorithm.

**Worked example** A growing cache starts at $C_0=0$ and adds $d$ values per token, $C_{n+1}=C_n+d$. Repeated substitution gives $C_n=nd$. With fixed capacity $M$, replacing the rule by $\min(M,C_n+d)$ guarantees $C_n\le M$.

**Try it**  Starting with 2, use $a_{n+1}=2a_n+1$ three times. Does $a_n=3\cdot2^n-1$ fit?

> [!success]- Worked solution · 181
> The values are 5, 11 and 23. The expression gives 2 at zero and substitution gives $2(3\cdot2^n-1)+1=3\cdot2^{n+1}-1$, verifying all steps.

### 182 · Graphs and dependencies

A graph contains vertices and edges. Directed edges have orientation. A directed acyclic graph has no directed cycle. A topological ordering lists every prerequisite before its dependents. A computation graph supports a forward traversal and then reverse differentiation.

**Worked example** For $u=ab$, $v=u+c$ and $L=uv$, $u$ feeds two later operations. A valid order is $a,b,c,u,v,L$. Reversing it accumulates both contributions to $u$ before propagating to $a,b$.

**Try it**  Can you evaluate $v$ before $c$? What happens if $u$ also requires the current $L$?

> [!success]- Worked solution · 182
> The first order lacks a required input. Adding a dependency from current $L$ back to $u$ introduces a cycle. A recurrence can instead use a previous time step or an explicitly defined solver.

### 183 · Computational complexity

Big O describes an asymptotic upper growth bound. Constants and lower-order terms still matter at practical sizes. Count work and memory separately. For a dense $T$ by $T$ score matrix both the number of entries and the number of pair comparisons grow quadratically with sequence length.

**Worked example** For $T=512$, one head has 262,144 scores. At $T=1024$ it has 1,048,576. A single four-byte array therefore grows from 1 MiB to 4 MiB. Optimized kernels may avoid storing the full table.

**Try it**  At fixed head width, increasing length from 256 to 768 changes the dense score count by what factor? What about a linear cache?

> [!success]- Worked solution · 183
> Length triples, so scores grow by $3^2=9$. Cache entries at fixed layer count and width grow by 3. A combined model's total runtime need not follow either factor exactly.

### 184 · Floating-point representation

Binary floating-point stores a sign, a finite significand and an exponent. A finite binary fraction has a denominator that reduces to a power of two. Since $1/10$ needs a factor of five, its binary expansion repeats. Rounding is unavoidable in ordinary binary formats.

**Worked example** $0.625=1/2+1/8=0.101_2$ is exact. In common binary double precision $0.1+0.2$ may differ slightly from 0.3. A practical approximate comparison uses $|a-b|\le\text{atol}+\text{rtol}\max(|a|,|b|)$ for finite numbers.

**Try it**  With absolute tolerance $10^{-8}$, relative tolerance $10^{-5}$ and values 100 and 100.0005, does this test pass?

> [!success]- Worked solution · 184
> The difference is 0.0005. The allowed error is just above 0.001, so yes. Choose tolerances according to units, precision and expected error.

### 185 · Numerical stability

Equivalent formulas can behave differently in finite precision. Subtracting almost equal values can remove useful digits. Exponentiating large logits can overflow. Transform the formula so intermediate values stay well scaled.

**Worked example** For scores 1000 and 999 compute $\ln(e^{1000}+e^{999})$ as $1000+\ln(1+e^{-1})\approx1000.31326$. In general subtract the maximum inside the exponentials, then add it back outside the logarithm.

**Try it**  Calculate softmax probabilities for these logits without constructing either huge exponential.

> [!success]- Worked solution · 185
> Use $[1,e^{-1}]$ divided by $1+e^{-1}$, giving approximately $[0.73106,0.26894]$. If every entry is masked to negative infinity, handle that case separately.

### 186 · Numerical linear algebra

Conditioning measures how sensitive the mathematical answer is to input changes. Stability concerns how an algorithm handles rounding. For an invertible matrix, the two-norm condition number is the largest singular value divided by the smallest. Large ratios warn about sensitive directions.

**Worked example** The diagonal entries 1 and 0.001 give condition number 1,000. In $Ax=b$, changing the second entry of $b$ by 0.0001 changes the matching solution entry by $0.0001/0.001=0.1$.

**Try it**  For diagonal entries 10 and 2, find the condition number. What happens if the second entry reaches zero?

> [!success]- Worked solution · 186
> The ratio is $10/2=5$. At zero an input direction is lost. The matrix is singular. In practice use a suitable solver with pivoting, QR or SVD and inspect the residual and sensitivity.

### 187 · Differential equations

A differential equation relates an unknown function to its derivatives. An initial condition selects a particular solution. The rule $dy/dt=-ky$ for constant $k>0$ says a larger current value decays faster in absolute units.

**Worked example** Try $y(t)=y_0 e^{-kt}$. Differentiation gives $-ky_0e^{-kt}=-ky(t)$, and at zero it equals $y_0$. Verification requires both the equation and the initial condition.

**Try it**  With $y_0=8$ and $k=\ln2$ per second, find the value after three seconds.

> [!success]- Worked solution · 187
> $8e^{-3\ln2}=8(2^{-3})=1$. Each second halves the value. The time unit must match the rate.

### 188 · Numerical differential equation solvers

Euler's method approximates a curve by a short tangent step. For $y'=f(t,y)$, choose time step $h$ and set $y_{n+1}=y_n+h f(t_n,y_n)$. Re-evaluate the slope after each move. This resembles gradient descent applied to continuous downhill motion.

**Worked example** With $y'=-y$, $y(0)=1$ and $h=0.5$, the first two values are 0.5 and 0.25. The exact value at time one is $e^{-1}\approx0.3679$. Coarse tangent steps have accumulated error.

**Try it**  Repeat with $h=0.25$ to time one. What happens with $h=3$?

> [!success]- Worked solution · 188
> Four steps multiply by $0.75^4\approx0.3164$, closer to the exact value. At $h=3$ the multiplier is $-2$, so the numerical solution oscillates and grows even though the true solution decays.

### 189 · Stochastic processes

A stochastic process is a collection of random variables indexed by time or another coordinate. A simple random walk adds independent $+1$ or $-1$ steps with equal probability. Each step has mean zero and variance one.

**Worked example** Starting from zero, after $n$ independent steps the mean remains zero while variance becomes $n$. Typical displacement measured by standard deviation is $\sqrt n$. Individual paths can travel far even when the average is zero.

**Try it**  After 100 steps find the standard deviation. Can the walk end at position 3?

> [!success]- Worked solution · 189
> The standard deviation is 10. Every step changes parity. An even number of steps from zero must end at an even number, so 3 is impossible.

### 190 · Markov chains

A first-order Markov model assumes that given the current state, older states add no information for the next one. Each row of its transition matrix contains probabilities for the next state. Row distributions advance by multiplication on the right.

**Worked example** Use quiet and active as abstract recording states. Let $P=\begin{bmatrix}0.9&0.1\\0.4&0.6\end{bmatrix}$. Starting quiet gives $[0.9,0.1]$ after one step. Two steps give $[0.9(0.9)+0.1(0.4),0.9(0.1)+0.1(0.6)]=[0.85,0.15]$.

**Try it**  Find a stationary active fraction $a$ that remains unchanged after one step.

> [!success]- Worked solution · 190
> Solve $a=0.1(1-a)+0.6a=0.1+0.5a$, giving $a=0.2$. A stable distribution describes long-run proportions under appropriate conditions. It does not prove the real recordings follow this model.

### 191 · Monte Carlo estimates

Monte Carlo methods approximate expectations by averaging random draws. For independent samples with finite variance, standard error falls as $1/\sqrt n$. The method is useful when direct integration would require too many grid points.

**Worked example** For uniform $U$ on $[0,1]$, $\mathbb E[U^2]=\int_0^1 u^2\,du=1/3$. A sample estimate averages the squares. Use the exact integral to check the simulation before trusting it on harder problems.

**Try it**  An estimate based on 2,500 independent samples has standard error 0.02. About how many samples target 0.005 under the same conditions?

> [!success]- Worked solution · 191
> Reduce the error by factor four, so multiply the sample count by sixteen. $2500(16)=40000$. Random variation means a single larger run need not be closer every time.

### 192 · Bayesian inference

Bayesian inference updates uncertainty about a parameter. The posterior density is proportional to likelihood times prior density. For a Bernoulli success probability $p$, a Beta prior with positive parameters $a,b$ is proportional to $p^{a-1}(1-p)^{b-1}$. Multiplying by $p^s(1-p)^f$ for $s$ successes and $f$ failures adds the counts to those exponents.

**Worked example** Start with a uniform Beta$(1,1)$ prior and observe 8 successes and 2 failures. The posterior is Beta$(9,3)$. Its mean is $9/(9+3)=0.75$. For Beta$(a,b)$ the mean is $a/(a+b)$.

**Try it**  Observe four more successes. Update the posterior and mean without recounting the earlier trials.

> [!success]- Worked solution · 192
> Start at Beta$(9,3)$ and add four to the first parameter. Beta$(13,3)$ has mean $13/16=0.8125$. Treating these as independent trials with a common probability is part of the model.

### 193 · Maximum likelihood estimation

Likelihood treats the observations as fixed and asks how well different parameter values explain them. For independent Bernoulli trials the log likelihood is $\ell(p)=s\ln p+f\ln(1-p)$. Maximizing it is equivalent to minimizing negative log likelihood.

**Worked example** For positive $s,f$, the slope $s/p-f/(1-p)$ is zero when $s(1-p)=fp$. Rearrange to $p=s/(s+f)$. The second derivative $-s/p^2-f/(1-p)^2$ is negative, confirming a maximum.

**Try it**  For 8 successes in 10, find the estimate. What if every trial succeeds?

> [!success]- Worked solution · 193
> The first estimate is 0.8. With all successes the likelihood increases to the boundary $p=1$. The zero-derivative argument for an interior solution no longer applies.

### 194 · Maximum a posteriori estimation

A MAP estimate chooses the most probable discrete parameter or a point of highest posterior density in the chosen continuous parameterization. In logs, maximize log likelihood plus log prior. A zero-mean Gaussian prior contributes a negative multiple of squared weight size, connecting MAP to quadratic regularization.

**Worked example** With Beta$(2,2)$ prior and 8 successes, 2 failures, the posterior is Beta$(10,4)$. Its density is proportional to $p^9(1-p)^3$. The maximizer is $9/(9+3)=0.75$, while the posterior mean is $10/14\approx0.714$.

**Try it**  Why do the MLE, MAP and posterior mean differ here?

> [!success]- Worked solution · 194
> The likelihood alone peaks at 0.8. The prior favors central values, moving the posterior peak to 0.75. The mean averages across the entire posterior shape, so it need not be the peak.

### 195 · Reinforcement learning

An agent observes a state, chooses an action under a policy, receives a reward and enters another state. A discounted return $G_t=\sum_{k=0}^{\infty}\gamma^k r_{t+k+1}$ values later rewards less for $0\le\gamma<1$. A state's value is its expected return under a policy.

**Worked example** For immediate reward 2 followed by 4 and then termination, with $\gamma=0.5$, the return is $2+0.5(4)=4$. Splitting off the first reward gives the recursive relation $G_t=r_{t+1}+\gamma G_{t+1}$.

**Try it**  Choose between 3 immediately or 5 one step later, with no other rewards. Compare $\gamma=0.5$ and 0.9.

> [!success]- Worked solution · 195
> At 0.5 the delayed reward is worth 2.5, so choose 3. At 0.9 it is worth 4.5, so wait. Reward definition and discounting shape learned behavior.

### 196 · Generative models

A generative model describes a distribution from which new examples can be drawn. An autoregressive model factors a sequence into conditional probabilities, $p(x_1,\ldots,x_T)=\prod_{t=1}^T p(x_t\mid x_{<t})$. Another approach samples hidden variables and maps them into observations.

**Worked example** If a particular three-symbol sequence receives conditional probabilities 0.5, 0.8 and 0.25, its probability is $0.5(0.8)(0.25)=0.10$. Negative log likelihood is $-\ln(0.10)\approx2.303$ nats. Add a stopping symbol when length is itself modeled.

**Try it**  At the first step A has probability 0.6 and B has 0.4. The best second choice after A has probability 0.5, after B it has 0.95. Does greedy selection find the best two-symbol sequence?

> [!success]- Worked solution · 196
> Greedy starts with A and reaches $0.6(0.5)=0.30$. Starting with B allows $0.4(0.95)=0.38$. The locally best next choice can miss the most probable complete sequence.

### 197 · Diffusion models

A diffusion model trains a network to reverse a gradual corruption process. In a common formulation $x_t=\sqrt{\bar\alpha_t}x_0+\sqrt{1-\bar\alpha_t}\epsilon$, with independent standard normal noise $\epsilon$ and a cumulative signal coefficient between zero and one. Give the network the noisy input and time index, then minimize squared error in predicted noise.

**Worked example** With $\bar\alpha_t=0.64$, the signal multiplier is 0.8 and the noise multiplier is 0.6. For scalar $x_0=2$ and a sampled $\epsilon=-1$, $x_t=1.6-0.6=1$. The training target for noise prediction is $-1$.

**Try it**  If both independent components have variance one, why are square roots used? What is the variance of their mixture?

> [!success]- Worked solution · 197
> Variance scales by the square of each multiplier and independent variances add. $0.8^2+0.6^2=1$. Generation also requires a reverse sampling rule and a schedule. A denoising loss alone does not specify that sampler.

## P · Read, derive and investigate

### 198 · Reading mathematical research papers

On a first pass find the research question, input, output, comparison and evidence. On a second pass create a symbol list with shapes and units. On a third, reproduce the smallest calculation. Separate what authors measured from what they hypothesize.

**Worked example** Suppose a paper gives $A=\operatorname{softmax}(QK^\top/\sqrt d)V$. With $Q,K$ shaped $[3,4]$ and $V$ shaped $[3,2]$, $d=4$. The score table is $[3,3]$, the divisor is 2 and weighting values gives $[3,2]$. Check which axis receives softmax and whether masking is used.

**Try it**  What would each output row be with zero query vectors, no bias and no mask? What changes with a causal mask?

> [!success]- Worked solution · 198
> All scores are zero. Equal probabilities give each output the mean of the three value rows. With a causal mask each row averages only the visible prefix, so the first returns the first value. This makes a small implementation test.

### 199 · Deriving an unfamiliar equation

Begin with definitions. Name intermediate values, check dimensions, do one reversible operation at a time and check boundary cases. For gradients, compare the result with a central difference on a tiny example.

**Worked example** Why divide a dot product by $\sqrt d$? Let $Z=\sum_i q_i k_i$. Assume independent products, and independent zero-mean unit-variance factors within each pair. Each product has mean zero and second moment $\mathbb E[q_i^2]\mathbb E[k_i^2]=1$. Therefore $\operatorname{Var}(Z)=d$ and $\operatorname{Var}(Z/\sqrt d)=1$.

**Try it**  At $d=64$, what is the unscaled standard deviation? Which step becomes unjustified if the products are correlated?

> [!success]- Worked solution · 199
> The standard deviation is $\sqrt{64}=8$ under the assumptions. With correlated terms, the variance of a sum includes twice the sum of pairwise covariances. Simply adding 64 unit variances can be wrong. The argument is an initialization rationale rather than a universal law.

### 200 · Independent mathematical research and problem solving

Turn “make the model better” into a measurable claim. Define the population, a baseline, a metric, an intervention, what you will hold fixed and a result that would change your mind. Preserve the code and data split needed to reproduce the outcome.

**Worked example** Does standardizing acoustic features improve detection on unseen recording days at a fixed review budget? Compare otherwise identical classifiers. Fit scaling on training only. Select thresholds on validation only. Score both on the same unseen days. Record day-level differences and the alert volume.

**Try it**  Across three held-out days, recall differences are $+0.12,-0.04,+0.01$. Report a summary and decide what you can responsibly claim.

> [!success]- Worked solution · 200
> Their equally weighted mean is $(0.12-0.04+0.01)/3=0.03$, a gain of three percentage points. One day worsened. Report each day, counts, review load and the small sample. Results motivate more independent tests. They do not establish general improvement or explain the animals' behavior.

## Lab 11 · A simulation with an exact answer

```cpp
#include <cmath>
#include <iostream>
#include <random>
int main() {
    std::mt19937 rng(11);
    std::uniform_real_distribution<double> uniform(0,1);
    constexpr int n=100000;
    double sum=0;
    for (int i=0;i<n;++i) {
        double u=uniform(rng);
        sum+=u*u;
    }
    double estimate=sum/n;
    double se=std::sqrt((1.0/5-1.0/9)/n);
    std::cout << estimate << ' ' << se << '\n';
}
```

Because $\int_0^1u^4du=1/5$ and $(\mathbb E[U^2])^2=1/9$, the standard error here is about 0.000943. The estimate should usually lie within a few standard errors of $1/3$. Repeat with different seeds. Look for a pattern over many runs rather than declaring one unlucky result a bug.

---

# Self-check · Seven ways to know when to move on

Use the row for the volume you just studied. These are open-book tasks on a first attempt. If one is difficult, the last column suggests a short return route. You can continue studying other branches while practicing that skill.

| Volume | Try without looking at the answer | Review |
|---|---|---|
| I | Three batches of 16 examples lose one quarter of their examples. How many remain? | 002–005, 019 |
| II | A sensor makes five cycles in 0.25 seconds. Sketch one cycle and label its period. | 050–053 |
| III | For four queries of width 3, six keys of width 3 and six values of width 5, trace the output shape. | 061, 066–067, Lab 3 |
| IV | A detector finds 45 out of 50 events and raises 15 false alerts. Compute precision and recall. | 084–085, 114 |
| V | For $L=(3w+2)^2$, derive the slope and evaluate at $w=1$. | 119–122 |
| VI | Starting at the same weight, take one step of size 0.01 and check the loss. | 144–145 |
| VII | At 12 kHz sampling, which positive bin detects 600 Hz in a 300-point DFT? | 167–176 |

> [!success]- Solutions to the seven checks
> **I.** $3(16)=48$. A quarter is 12, leaving 36.
>
> **II.** $5/0.25=20$ Hz. The period is $1/20=0.05$ seconds. For a sine starting at zero, label the peak at 0.0125 s, the downward crossing at 0.025 s and the trough at 0.0375 s.
>
> **III.** $[4,3][3,6]$ gives $[4,6]$ scores. After row normalization, $[4,6][6,5]$ gives $[4,5]$.
>
> **IV.** Precision is $45/(45+15)=75\%$. Recall is $45/50=90\%$.
>
> **V.** The inside slope is 3, so $L'=6(3w+2)$. At 1 this gives 30.
>
> **VI.** $w=1-0.01(30)=0.7$. Loss falls from $5^2=25$ to $4.1^2=16.81$.
>
> **VII.** Bin spacing is $12000/300=40$ Hz. Divide 600 by 40 to obtain bin 15.

# Practice studio · Put multiple lessons together

These projects have no deadlines. Each starts with a small, fully checkable version. Use the worked solutions after trying the problem. The extensions are open-ended and include criteria for judging your own implementation.

## Project A · An image classifier you can compute on paper

A toy grayscale image contains four pixels with values between zero and one. Flatten each row from left to right, reading the top row first. Class 1 means the bottom half is brighter. Ties belong to class 0. Begin with

$$
I=\begin{bmatrix}0.1&0.2\\0.8&0.9\end{bmatrix},\qquad
w=[-1,-1,1,1],\qquad b=0.
$$

1. Compute $z=w\cdot x+b$. Explain what the signs of the weights do.
2. Convert the score to $p=1/(1+e^{-z})$, the sigmoid. Show this equals the probability of the second option under two logits $[0,z]$.
3. Predict class 1 if $p>0.5$. Calculate the loss for the correct label.
4. Use the gradient with respect to $z$ from Lesson 157. Compute one weight and bias update at learning rate 0.1.
5. Add 0.1 to every original pixel before training. Does the original score change? What happens after the update?

> [!success]- Worked solution · Image classifier
> The flattened input is $[0.1,0.2,0.8,0.9]$. The dot product is $-0.1-0.2+0.8+0.9=1.4$. The rule subtracts the top sum from the bottom sum.
>
> Softmax gives $e^z/(1+e^z)$. Divide top and bottom by $e^z$ to obtain the sigmoid. At 1.4 it gives about 0.80218. The prediction is class 1 and the loss is $-\ln(0.80218)\approx0.22042$.
>
> For the positive class the logit gradient is $p-1\approx-0.19782$. Multiply by each pixel for its weight gradient and by one for the bias. Subtracting the gradient times 0.1 gives weights about $[-0.99802,-0.99604,1.01583,1.01780]$ and bias 0.01978.
>
> A uniform brightness increase adds the increase times the sum of the weights. Initially their sum is zero. After the update the sum is about 0.03956, so the score increases by about 0.00396. A training step improved one example but weakened a useful invariance.

### Lab 12 · Forward pass and update

```cpp
#include <array>
#include <cmath>
#include <iostream>
#include <numeric>
int main() {
    std::array<double,4> x{0.1,0.2,0.8,0.9}, w{-1,-1,1,1};
    double b=0;
    auto score=[&] { return std::inner_product(x.begin(),x.end(),w.begin(),b); };
    double z=score();
    double p=1/(1+std::exp(-z));
    std::cout << z << ' ' << p << ' ' << -std::log(p) << '\n';
    double g=p-1;
    for (int j=0;j<4;++j) w[j]-=0.1*g*x[j];
    b-=0.1*g;
    double after=score();
    for (auto& pixel:x) pixel+=0.1;
    std::cout << after << ' ' << score()-after << '\n';
}
```

**Extend it.** Generate all 16 binary 2 by 2 images. Label them with the stated rule. Try an unconstrained model and a model that uses only the difference between row sums. Test both on equal-brightness images and on shifted brightness levels. Keep original images and their modified copies together when splitting. Report whether the sign of each classification changes under a uniform offset.

## Project B · One tiny language model

Your training sequence is `A B A A B A B`. Use only adjacent pairs. Do not wrap the last token back to the first. The possible next symbols are A and B.

1. Count the successors of each symbol and form a two-row conditional probability table.
2. Score the separate evaluation sequence `A B B A`. Which transition makes raw log loss fail?
3. Add one to every cell, renormalize and calculate mean loss in nats and perplexity.
4. Compare with the uniform two-choice baseline. What evidence would you need before claiming a general improvement?

> [!success]- Worked solution · Language
> From A the successors are B, A, B, B, so the counts for A and B are $[1,3]$. From B the two observed successors are both A, giving $[2,0]$. The final B supplies no successor.
>
> The unsmoothed rows are $[1/4,3/4]$ and $[1,0]$. The evaluation pair B to B receives zero probability. The sequence has infinite negative log likelihood.
>
> Smoothed rows are $[2/6,4/6]$ and $[3/4,1/4]$. Evaluation gives probabilities $2/3,1/4,3/4$. Their product is $1/8$, so mean loss is $-\ln(1/8)/3=\ln2$. Perplexity is 2.
>
> The uniform baseline also gives product $(1/2)^3=1/8$. The smoothed model ties it here. More independent evaluation sequences are necessary. Report the tie honestly.

**Extend it.** Replace the counts with a trainable two-by-two table of logits initialized to zero. For each observed pair, select the row, calculate its two softmax probabilities and subtract one from the true column to get the gradient. Update that row only. Verify the first A-to-B update increases B's probability. Compare a full pass with a full-batch gradient calculated before any updates.

## Project C · An acoustic experiment without a hydrophone

Use synthetic tones before trying recordings. A waveform consists of one second at 8,000 samples per second. The positive class contains a 1 kHz tone. The negative class contains a 1.5 kHz tone. Vary the starting phase independently of class. Add independent noise with the same distribution to both groups.

1. With 400-sample frames and hop 200, how many complete frames fit? Which bins correspond to the two tones?
2. Propose a two-feature representation that ignores starting phase for ideal complete cycles.
3. Design a train/test split that avoids repeating the same clean waveform with slightly different noise.
4. Add a challenge set at 980 and 1,020 Hz. Explain why a detector looking only at one exact bin can fail.
5. Before applying the idea to animals, list two conclusions this toy task cannot support.

> [!success]- Worked solution · Audio
> $1+\lfloor(8000-400)/200\rfloor=39$ frames. Spacing is $8000/400=20$ Hz. The two tone indices are 50 and 75.
>
> Use mean squared magnitudes of bins 50 and 75. With a rectangular window and these exact grid-aligned tones, changing initial phase rotates the complex coefficient while preserving magnitude. Noise and window choice complicate this behavior.
>
> Group all variants of the same clean source in a single split. Sample fresh phases and noise for held-out examples. In a real study, group by independent encounter, site or session according to the question.
>
> The challenge tones fall in bins 49 and 51. For a rectangular window they can give nearly zero energy in bin 50. Compare summing a band around 50 with a single-bin detector. Validate how the wider band changes false alarms.
>
> Synthetic tone accuracy cannot establish real call detection, species identity, behavioral meaning or a translation. Each needs independent evidence.

**Extend it.** Vary noise amplitude and record the recall at a fixed false-positive rate. Choose the threshold on validation data. Preserve the final test data for a single comparison. In a scientific report include the recording unit, noise model and exact failure cases.

## Project D · Budget a workstation experiment

You have 16 GiB available in this invented budget. Reserve 3 GiB for runtime and other use. A model has 100 million parameters. Budget 16 bytes per parameter for FP32 weights, gradients and two optimizer moments. At context 512, suppose measured extra activation memory is 1.2 GiB per example and scales linearly with batch for the tested regime.

1. Estimate persistent state in GiB and the largest whole microbatch allowed by this simplified calculation.
2. Choose a microbatch and accumulation count for 8,192 trained targets per update.
3. A run is measured at 2,048 targets per second. Estimate training time for 5,000 updates.
4. What would make those projections unreliable?

> [!success]- Worked solution · Compute
> $100000000(16)=1.6\times10^9$ bytes. Dividing by $2^{30}$ gives about 1.49 GiB. The activation budget is $16-3-1.49=11.51$ GiB. $11.51/1.2\approx9.59$ gives a theoretical maximum of nine examples under the assumed scaling.
>
> Eight examples with two accumulation steps gives $8(512)(2)=8192$ targets. Four with four yields the same count with more headroom.
>
> Each update takes $8192/2048=4$ seconds. Total time is 20,000 seconds, or 5 hours 33 minutes 20 seconds, before overhead excluded from the throughput measurement.
>
> Temporary allocations, memory fragmentation, context changes, padding, evaluation and checkpoint time can alter the result. Run a short probe including an optimizer update and measure the actual peak. A calculation is useful for choosing the first probe.

---

# Reference · Mathematical notation in plain English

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

## Translate a paper's equation into a loop

$$
\theta^*=\arg\min_{\theta}\frac1N\sum_{i=1}^N\big(f_\theta(x_i)-y_i\big)^2
$$

Say it in ordinary English. Find the parameters that make the average squared prediction error as small as possible.

1. $i$ chooses one example. $N$ counts the examples.
2. $x_i$ is its input. $y_i$ is the observed answer.
3. $f_\theta$ is the prediction rule with the current parameters.
4. Subtraction measures signed error. Squaring penalizes misses in either direction.
5. Sum the squared errors, then divide by $N$.
6. The star denotes a chosen optimal parameter setting. The formula specifies the goal. It does not specify whether to use a direct solution, gradient descent or another algorithm.

Before translating a formula to code, identify the index ranges, which dimensions disappear under sums, what stays fixed during differentiation, whether the logarithm has a valid argument and what should happen on a tiny input.

## A reusable study note

Copy these prompts into your own notes whenever a topic takes more than one sitting.

- **Idea in my words** — What is changing or being measured?
- **Symbols and units** — What does each letter stand for here?
- **Small example** — Can I calculate one result without code?
- **Why it works** — Which earlier fact or definition supports the key step?
- **Failure case** — What changes if an assumption is false?
- **Program check** — Which result should my implementation produce?
- **Next question** — What would I like to try with a new input?

## Where to pause

If you can explain one new calculation and check it independently, you have a useful stopping point. When you return, change a number and repeat the calculation before reading the next lesson. The ability to reconstruct a result is more valuable than recognizing it on a page.