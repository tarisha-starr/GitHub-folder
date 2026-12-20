# Make It or Break It retreat page: changes to paste in

Page: https://couplestherapy.co.nz/make-it-or-break-it-retreat/

I couldn't change the live page from here because there's no WordPress login in
this session. Each change below gives you the text to find in the WordPress
editor and what to paste in its place. Use the code editor for the custom HTML
block (Ctrl+Shift+Alt+M, or the three dots, then Code editor). Screenshots of
how it looks are in this folder.

## 1. "Time for men" and "Time for women", with the paragraphs split

Find the block that starts `<div><h3>The men with Mark</h3>` and the one that
starts `<div><h3>The women with Tarisha</h3>`. Replace each whole line with:

```html
<div><h3>Time for men</h3><p>You talk honestly with other men who are in the same place. What are you angry about? Where have you given up?</p><p>Mark will challenge you on <strong>how you show up</strong> with your partner, and you’ll practise staying present when she’s upset.</p><p>You’ll also find a way to tell her <em>what you long for and need</em>, so she can hear it and give it to you.</p></div>

<div><h3>Time for women</h3><p>You share your resentments and your hurts, and you feel <strong>deeply understood</strong> by other women. You connect with what you long for.</p><p>Then Tarisha helps you <strong>find the words</strong> to say to your partner in a way he can hear, so he can give you <em>exactly what you want</em>.</p></div>
```

The section heading above them still says "Time for the men and time for the
women", so it now repeats. Ideas for that heading:
- Some time apart
- Time apart
- Men and women, apart for a while

## 2. "You don't have to make a final decision" split into three lines

Find the paragraph that starts `<p class="r-after-cards" style="text-align:center">You don’t have to make a final decision`
(near "If you make it / If you break it"). Replace the whole paragraph with:

```html
		<p class="r-after-cards" style="text-align:center">You don’t have to make a final decision by the last day.</p>
		<p class="r-after-cards" style="text-align:center">After the retreat, Tarisha is happy to support you with <strong>one-on-one sessions</strong>, so you get really clear about your decision.</p>
		<p class="r-after-cards" style="text-align:center">Or so you can put what you learned into practice and <em>be happy and laugh together again</em>.</p>
```

## 3. "Where it happens" before "Your guides"

Cut the whole Castaways section, from `<section class="r91 bm-ven">` to its
closing `</section>`, and paste it just above the "Your guides, Tarisha and
Mark" section (`<section class="r91 r-light">` with `r-photo-left`). The order
then runs: Kind words from clients, Where it happens, Your guides, Questions
couples ask, and the last booking button.

If the two sections live in separate blocks, drag the Castaways block above the
guides block instead.
