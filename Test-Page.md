
# Table of Contents
- [Heading 1](#heading-1)
  - [Heading 2](#heading-2)
    - [Heading 3](#heading-3)
  - [Registers](#registers)

# Heading 1

This is the first level heading

A second paragraph

## Heading 2

This is a second level heading

Another paragraph

### Heading 3

This is a third level heading

This is some pre text. I need to make sure I don't
try to expand anything in it

<div>
<pre>
This is some pre text with
some @{bold, bold text} that shouldn't
get expanded. It also has some ```back ticks```
that also shouldn't get expanded.
</pre>
</div>

Heading 1    |Heading 2   
-------------|--------------
 Data 1      | Data 2     
 Data 3      | Data 4     

Heading 1       |Heading 2      
----------------|------------------------------------------------------------------------------------------------------------------------------------------------------------
Subheading 1    |Subheading 2   
 Data 1         | This is some long data that will likely cause this table row to wrap. I want to see what it does so that I can deal with thinks like the text template.
 Data 3         | Data 4        
 Data 5         | Data 6        

```c
This is a block of C code
```

This is a text block with a list in it

- one
    - two
    - three
- 

And this is another list with a checklist in it

- [ ] one
- [ ] two
- [x] three
    - [ ] four
    - [ ] five
        - [x] six
- seven

This is some **bold** text, some *italic* text, and some ~~striked~~ text.

This is an ordered list:

1. One
    a. Two
    b. Three
2. Four

This is a variable list

<div>
<div class='shorte_variable_list'><div class='var_name'>A,B</div><div class='var_def'><div class='tblkps' >This is the definition of A,B and it contains
some important information. It also includes a list
</div>
<div class='tblkps' ></div>
<ul><li> One <ul><li >Two</li> </ul></li></ul><div class='tblkps' >And a second paragraph</div>
</div><div class='var_name'>Two</div><div class='var_def'><div class='tblkps' >This is the definition of Two</div>
</div></div>
</div>

This is a block of source code:

```c
int main(void)
{
    printf("Hello world!\n");
}
```

Followed by a structure definition

<div>

<div class='bordered' >
<div style='background-color:#ccc;padding:10px;'><b>Struct:</b> my_struct</div>
<div>
    <div style="margin-left: 10px;margin-top:10px;">
        
            <div>
                <div class='cb_title'>Description:</div>
                <p style="margin-left: 10px; margin-top: 5px; margin-bottom: 5px;"><div class='tblkps' >This is a description of my struct right here that
wraps across multiple lines and has a list in it
</div>
<div class='tblkps' ></div>
<ul><li> one <ul><li >two</li> </ul></li><li >three</li> </ul><div class='tblkps' >and some additional data.</div>
</p>
            </div>
        
    </div>
</div>
<div>
    <div style="margin-left: 10px;overflow:hidden;">
        <div class='cb_title'>Fields:</div>
        <div style="margin:0px;"><table class='bordered'>
<tr><th colspan='4'>Struct Fields</th></tr>

<tr class='header'>
  <td>Width</td>
  <td>Name</td>
  <td>Description</td>
</tr><tr>
    <td>8x8</td><td>serial_number</td><td><div class='tblkps' >The serial number of the device
with some more description
</div>
</td></tr>
<tr>
    <td>8x12</td><td>part_number</td><td><div class='tblkps' >The part number of the device</div>
</td></tr>
<tr>
    <td>4</td><td>some_number</td><td><div class='tblkps' >Some random 4 byte number</div>
</td></tr>
</table><br/></div>
        
            <div>
                <div class='cb_title'>See Also:</div>
                <p style="margin-left: 10px; margin-top: 5px; margin-bottom: 5px;">This is some other information about the structure here.</p>
            </div>
        
    </div>
</div>
</div><br/>
</div>

And an enumeration

<div>

<div class='bordered' >
<div style='background-color:#ccc;padding:10px;'><b>Enum:</b> e_loopback</div>
<div>
    <div style="margin-left: 10px;">
            <div>
                <div class='cb_title'>Description:</div>
                <p style="margin-left: 10px; margin-top: 5px; margin-bottom: 5px;"><div class='tblkps' >The loopback interface point</div>
</p>
            </div>
        
    </div>
</div>
<div>
    <div style="margin-left: 10px;">
        <div class='cb_title'>Values:</div>
        <div style="margin:0px;"><table class="bordered" style="margin-left:5px"><tr><th colspan='3'>Enum Values</th></tr>

<tr class='header'>
  <td>Name</td>
  <td>Description</td>
</tr><tr valign=top>
      <td colspan='1'><a name="LOOPBK_DIGITAL_NEAR_DATA"></a>LOOPBK_DIGITAL_NEAR_DATA</td>
      <td colspan='1'><div class='tblkps' >Digital Near data loopback. Deprecated, replaced by CS4224_LOOPBK_DUPLEX_NEAR_DATA</div>
</td>
</tr>
<tr valign=top>
      <td colspan='1'><a name="LOOPBK_DUPLEX_NEAR_DATA"></a>LOOPBK_DUPLEX_NEAR_DATA</td>
      <td colspan='1'><div class='tblkps' >Duplex Near data loopback</div>
</td>
</tr>
<tr valign=top>
      <td colspan='1'><a name="LOOPBK_DIGITAL_FAR_DATA"></a>LOOPBK_DIGITAL_FAR_DATA</td>
      <td colspan='1'><div class='tblkps' >Digital Far data loopback. Deprecated, replaced by CS4224_LOOPBK_DUPLEX_FAR_DATA</div>
</td>
</tr>
<tr valign=top>
      <td colspan='1'><a name="LOOPBK_DUPLEX_FAR_DATA"></a>LOOPBK_DUPLEX_FAR_DATA</td>
      <td colspan='1'><div class='tblkps' >Duplex Far data loopback</div>
</td>
</tr>
</table></div>
        
    </div>
</div>
</div><br/>
</div>

And a function prototype

<div>

        <div class="bordered" ">
            <div style='background-color:#ccc;padding:10px;'><b>Function:</b> my_function() </div>
            <div class='prototype' style="font-size: 0.9em;">
                <div style="margin-left: 10px; margin-top: 10px;">
                    
            <div>
                <div class='cb_title'>Description:</div>
                <p style="margin-left: 10px; margin-top: 5px; margin-bottom: 5px;"><div class='tblkps' >This is a description of my function with some more text
and blah blah blah. I'm sure if I put enough text here then
it will likely wrap but I'm not absolutely sure. We'll see
what it looks like when it is actually formatted. 
</div>
<div class='tblkps' ></div>
<ul><li> It should support lists <ul><li >And sub-items</li> </ul></li></ul><div class='tblkps' >And new paragraphs.</div>
<div class='tblkps' ></div>
<div class='shorte_indented_code_block'>Indented text partially works but is not particularly
robust.<br/><br/>and it could use some work
</div>
<div class='tblkps' ></div>
<ul><li> Another list <ul><li >With some more info</li> </ul></li></ul><div class='tblkps' ><table class='bordered' ><tr><th colspan='2'>An inlined table title</th></tr>
<tr class='header'>
<td   class='header'><div class='tblkp' >Heading One</div>
</td>
<td   class='header'><div class='tblkp' >Heading Two</div>
</td>
</tr>
<tr>
<td  ><div class='tblkp' >Col 1</div>
</td>
<td  ><div class='tblkp' >Col 2</div>
</td>
</tr>
<tr>
<td colspan='2'  class='subheader'><div class='tblkp' >Subheading 1</div>
</td>
</tr>
<tr>
<td  ><div class='tblkp' >Col 3</div>
</td>
<td  ><div class='tblkp' >Col 4</div>
</td>
</tr>
</table>
</div>
</p>
            </div>
        
        <div>
            <div class='cb_title'>Prototype:</div>
            <div style="margin-left: 15px; margin-right:15px; font-family:courier new;">
                
<div class='code2'>
<div class='snippet' style='white-space:pre-wrap;'><span class='kw'>int</span> my_function(<span class='kw'>int</span> val1 [], <span class='kw'>int</span> val2 [][5]);</div>
</div>

<br/>

            </div>
        </div>
        
        <div>
            <div class='cb_title'>Params:</div>
            <div style="margin-left: 0px;">
                <table style="margin-left: 10px; margin-top: 5px; margin-bottom: 5px; border: 0px solid black;">
                    
                        <tr style='border-bottom:1px solid #ccc;'>
                            <td style="vertical-align:text-top;border: 0px;">int</td>
                            <td style="vertical-align:text-top;border: 0px;"><b>val1</b></td>
                            <td style="vertical-align:text-top;font-family: courier new; border: 0px;">[I]</td>
                            <td style="vertical-align:text-top;border: 0px;">-</td>
                            <td style="vertical-align:text-top;border: 0px;"><div class='tblkps' >1 = blah blah</div>
<div class='shorte_indented_code_block'>and more blah blah
plus blah;
</div>
<div class='tblkps' >2 = blah blah blah and
</div>
<div class='shorte_indented_code_block'>some more blah blah blah</div>
<div class='tblkps' >0 = turn <i>beacon</i> on
</div>
</td>
                        </tr>
                        <tr style='border-bottom:1px solid #ccc;'>
                            <td style="vertical-align:text-top;border: 0px;">int</td>
                            <td style="vertical-align:text-top;border: 0px;"><b>val2</b></td>
                            <td style="vertical-align:text-top;font-family: courier new; border: 0px;">[I/O]</td>
                            <td style="vertical-align:text-top;border: 0px;">-</td>
                            <td style="vertical-align:text-top;border: 0px;"><div class='tblkps' ><b>1</b> = blah blah</div>
<div class='tblkps' ><b>2</b> = blah blah blah
</div>
</td>
                        </tr>
                </table>
            </div>
        </div>
        
            <div>
                <div class='cb_title'>Returns:</div>
                <p style="margin-left: 10px; margin-top: 5px; margin-bottom: 5px;">TRUE on success, FALSE on failure</p>
            </div>
        
<div>
    <div class='cb_title'>Example:</div>
    <div style="margin-left: 10px; margin-top: 5px;margin-bottom:0px;">
    The following example demonstrates the use of this prototype:<br>
    </div>
    
<div class='code_header' style='width:80%;margin-left:10px;margin-top:2px;;'>
<span style='text-decoration:none;color:#ccc;' onmouseover="this.style.color='#0000ff';" onmouseout="this.style.color='#ccc';" onclick="e=document.getElementById('snippet_2');display_code(e.innerHTML);">View Source</span> |
<span style='text-decoration:none;color:#ccc;' onmouseover="this.style.color='#0000ff';" onmouseout="this.style.color='#ccc';" onclick="print_code(document.getElementById('snippet_2').innerHTML);">Print</span>
</div>

<div class='code2'>
<div class='snippet' style='white-space:pre;'><div style='width:40px;float:left;white-space:pre;color:#ccc;'>001  
002  
003  
004  
005  
006  
</div><div style='float:left;white-space:pre;width:600px;'>rc = my_function(val);<br/><br/><span class='kw'>if</span>(rc != 0)<br/>{<br/>    printf(<span class="str">"Uh oh, something bad happened!\n"</span>);<br/>}</div><div style='clear:both;'></div></div>
</div>

<div class='source' id="snippet_2">
<div class='snippet'>rc&nbsp;=&nbsp;my_function(val);<br/><br/>if(rc&nbsp;!=&nbsp;0)<br/>{<br/>&nbsp;&nbsp;&nbsp;&nbsp;printf("Uh oh, something bad happened!\n");<br/>}</div>
</div>

<br/>

</div>

                <div>
                    <div class='cb_title'>Pseudocode:</div>
                    <div style="margin-left: 10px; margin-top: 5px;">
                        The following pseudocode describes the implementation of this method:<br>
                    </div>
                    
<div class='code_header' style='width:80%;margin-left:10px;margin-top:2px;;'>
<span style='text-decoration:none;color:#ccc;' onmouseover="this.style.color='#0000ff';" onmouseout="this.style.color='#ccc';" onclick="e=document.getElementById('snippet_1');display_code(e.innerHTML);">View Source</span> |
<span style='text-decoration:none;color:#ccc;' onmouseover="this.style.color='#0000ff';" onmouseout="this.style.color='#ccc';" onclick="print_code(document.getElementById('snippet_1').innerHTML);">Print</span>
</div>

<div class='code2'>
<div class='snippet' style='white-space:pre;'><div style='width:40px;float:left;white-space:pre;color:#ccc;'>001  
002  
003  
004  
005  
006  
007  
008  
</div><div style='float:left;white-space:pre;width:600px;'><span class="cmt">// Blah blah blah</span><br/>call_sub_function()<br/><br/><span class='kw'>if</span>(blah)<br/>{<br/>    <span class="cmt">// Do something else</span><br/>    my_function();<br/>}</div><div style='clear:both;'></div></div>
</div>

<div class='source' id="snippet_1">
<div class='snippet'>// Blah blah blah<br/>call_sub_function()<br/><br/>if(blah)<br/>{<br/>&nbsp;&nbsp;&nbsp;&nbsp;// Do something else<br/>&nbsp;&nbsp;&nbsp;&nbsp;my_function();<br/>}</div>
</div>

<br/>

                </div>
            
                </div>
            </div>
        </div>
        
</div>

Finally we have a quote

> This is a random quote from somebody. It might contain an embedded list:
> 
> 
> - one
>     - two
>         - three
> 
> 
> 
> or perhaps even an embedded table:
> 
> One      |Two     
> ---------|---------
>  Three   | Four   
> 
> 

## Registers