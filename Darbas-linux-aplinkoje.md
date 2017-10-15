<p>Programa veikia linux aplinkoje naudojant pagalbinę&nbsp;<a href="https://www.winehq.org" target="_blank">wine programą</a>.&nbsp;</p>
<p>Linux aplinkoje su wine programa instaliuojama taip:</p>
<ul>
<li>įdiegti MS .NET 2.0&nbsp;konsolės komandiniame lange įvykdžius:&nbsp;<code>winetricks dotnet20</code>&nbsp;;</li>
<li>įdiegti MS GDI+&nbsp;konsolės komandiniame lange įvykdžius: <code>winetricks gdiplus_winxp</code>;</li>
<li>įdiegti programą Apskaita5 per wine emuliatorių.</li>
</ul>
<p>P.S. Dirbant linux aplinkoje blogai veikia dokumentų print preview forma, i&scaron;darkomas vaizdas, bet spausdina teisingai.</p>
<p>P.P.S. Naudojant programą linux aplinkoje su MySql serveriu jo&nbsp;konfiguracijos faile&nbsp;/etc/my.cnf po [mysqld] reikia įterpti eilutę&nbsp;<code>lower_case_table_names = 1</code></p>