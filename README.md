<div align="center">

<h1>serv</h1>

<a href="https://github.com/Tape-Out/xrspec"><img alt="spec" src="https://img.shields.io/badge/spec-v0.3-2E3440?style=flat-square"></a>
<img alt="lang" src="https://img.shields.io/badge/lang-verilog-4C6A92?style=flat-square">
<a href="LICENSE-MIT"><img alt="MIT" src="https://img.shields.io/badge/MIT-5E81AC?style=flat-square"></a>
<a href="LICENSE-APACHE"><img alt="Apache-2.0" src="https://img.shields.io/badge/Apache--2.0-6D8CB5?style=flat-square"></a>
<a href="LICENSE-MULAN"><img alt="MulanPSL-2.0" src="https://img.shields.io/badge/MulanPSL--2.0-8FC6D6?style=flat-square"></a>

<sub>Olof Kindgren's bit-serial RV32I core, taken as a black box.</sub>

</div>

<hr>

<h3>Configuration</h3>

<div align="center">
<table>
<tr><th align="center" valign="middle"><small>Knob</small></th><th align="center" valign="middle"><small>Default</small></th><th align="center" valign="middle"><small>Type / Domain</small></th><th align="center" valign="middle"><small>Description</small></th></tr>
<tr><td align="center" valign="middle"><small><code>preRegister</code></small></td><td align="center" valign="middle"><small><code>1</code></small></td><td align="center" valign="middle"><small><code>[0, 1]</code></small></td><td align="center" valign="middle"><small>Parameter preRegister</small></td></tr>
<tr><td align="center" valign="middle"><small><code>resetPc</code></small></td><td align="center" valign="middle"><small><code>0</code></small></td><td align="center" valign="middle"><small><code>[0, 4294967295]</code></small></td><td align="center" valign="middle"><small>Parameter resetPc</small></td></tr>
<tr><td align="center" valign="middle"><small><code>rfL2d</code></small></td><td align="center" valign="middle"><small><code>10</code></small></td><td align="center" valign="middle"><small><code>[4, 16]</code></small></td><td align="center" valign="middle"><small>Parameter rfL2d</small></td></tr>
<tr><td align="center" valign="middle"><small><code>rfWidth</code></small></td><td align="center" valign="middle"><small><code>2</code></small></td><td align="center" valign="middle"><small><code>[1, 4]</code></small></td><td align="center" valign="middle"><small>Parameter rfWidth</small></td></tr>
<tr><td align="center" valign="middle"><small><code>w</code></small></td><td align="center" valign="middle"><small><code>1</code></small></td><td align="center" valign="middle"><small><code>[1, 4]</code></small></td><td align="center" valign="middle"><small>Parameter w</small></td></tr>
<tr><td align="center" valign="middle"><small><code>withCsr</code></small></td><td align="center" valign="middle"><small><code>1</code></small></td><td align="center" valign="middle"><small><code>[0, 1]</code></small></td><td align="center" valign="middle"><small>Parameter withCsr</small></td></tr>
<tr><td align="center" valign="middle"><small><code>align</code></small></td><td align="center" valign="middle"><small><code>False</code></small></td><td align="center" valign="middle"><small><code>bool</code></small></td><td align="center" valign="middle"><small>Feature toggle align</small></td></tr>
<tr><td align="center" valign="middle"><small><code>compressed</code></small></td><td align="center" valign="middle"><small><code>False</code></small></td><td align="center" valign="middle"><small><code>bool</code></small></td><td align="center" valign="middle"><small>Feature toggle compressed</small></td></tr>
<tr><td align="center" valign="middle"><small><code>debug</code></small></td><td align="center" valign="middle"><small><code>False</code></small></td><td align="center" valign="middle"><small><code>bool</code></small></td><td align="center" valign="middle"><small>Feature toggle debug</small></td></tr>
<tr><td align="center" valign="middle"><small><code>mdu</code></small></td><td align="center" valign="middle"><small><code>False</code></small></td><td align="center" valign="middle"><small><code>bool</code></small></td><td align="center" valign="middle"><small>Feature toggle mdu</small></td></tr>
</table>
</div>

<hr>

<h3>Usage</h3>

```console
$ ran lint serv
$ ran test serv
$ ran export serv -f rdl
```

<hr>

<h3>License</h3>

Licensed under [MIT](LICENSE-MIT), [Apache-2.0](LICENSE-APACHE), or [MulanPSL-2.0](LICENSE-MULAN).
