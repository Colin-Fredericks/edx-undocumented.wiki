You can use the `symbolicinput` problem tag to grade matrices and imaginary numbers. The one below is a simple example, but you can also grade more complex matrices that have equations in them. Things like 
`[[cos(theta),i*sin(theta)],[i*sin(theta),cos(theta)]]` 
will work just fine.

Here's a sample problem to build from:

```xml
<problem>
  <symbolicresponse cfn="symmath_check" answer="[[1,0,0],[0,1,0],[0,0,1]]" options="matrix,imaginary" state="unsubmitted">
    <p>This is a sample problem for entering a matrix. But not, like, <em>The</em> Matrix.</p>
    <label>Enter a 3x3 identity matrix below.</label>
    <description>You can enter matrices in the form [ [q, w, e], [r, t, y], [u, i, o] ]</description>
    <textline size="80" math="1" />
    
    <solution>
      <div class="detailed-solution">
        <p>Explanation</p>
        <p>The Identity Matrix has 1 on the diagonal, and 0 everywhere else. The 3x3 case looks like this:</p>
        <p>\[ I = \left[ \begin{matrix} 1 &amp; 0 &amp; 0 \\ 0 &amp; 1 &amp; 0 \\ 0 &amp; 0 &amp; 1 \end{matrix} \right] \]</p>
      </div>
    </solution>
    
  </symbolicresponse>
</problem>
```