                :::::::::  :::::::::: ::::::::  :::::::::: :::::::::::
               :+:    :+: :+:       :+:    :+: :+:            :+:
              +:+    +:+ +:+       +:+        +:+            +:+
             +#++:++#:  +#++:++#  +#++:++#++ +#++:++#       +#+
            +#+    +#+ +#+              +#+ +#+            +#+
           #+#    #+# #+#       #+#    #+# #+#            #+#
          ###    ### ########## ########  ##########     ###


Anwendung zum Neustart eines ZX Spectrum Next.

Zum Neustart des Rechners kann über NextREG 0x02 ("reset") entweder ein Soft-
oder Hardwarereset ausgelöst werden. Ausserdem können beliebige Werte in dieses
Register geschrieben werden ("special reset") ...

________________________________________________________________________________
HILFE

Reset system (hard-/softreset)

RESET [-H][-S][-r x][-h|-v]

 -H[ard]     hardware reset
 -S[oft]     software reset
 -r[eset]    special reset "x"
 -h[elp]     print this help
 -v[ersion]  print version info

________________________________________________________________________________
VERSIONSGESCHICHTE

0.1.0   Erste Version
0.1.1   Anpassungen für NextZXOS 2.10 und z88dk 2.5
0.1.2   Housekeeping (Refactoring, MAKEFILE, ...)

________________________________________________________________________________
S. Zell, 29.12.2026
