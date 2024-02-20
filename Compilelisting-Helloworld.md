``

``
`` 

15655-PL5  IBM(R) Enterprise PL/I for z/OS       V5.R3.M0 (Built:20231107)                      2024.02.20 04:56:54   Page     1
-                     Options Specified
0  Install:
0  Command: XINFO(XML),OPTIONS,SOURCE,MACRO,NEST,OPTIMIZE(3)
0  Install:
-                     Options Used
0     NOAGGREGATE
        ARCH(9)
        ASSERT(ENTRY)
      NOATTRIBUTES
        BACKREG(5)
        BIFPREC(15)
        BLANK('05'X)
        BLKOFF
        BRACKETS('��')
        CASE(UPPER)
        CASERULES( KEYWORD( MIXED ) )
        CEESTART(FIRST)
        CHECK( NOCONFORMANCE NOSTORAGE )
        CMPAT(V2)
        CODEPAGE(01140)
      NOCOMMON
      NOCOMPILE(S)
      NOCOPYRIGHT
        CSECT
        CSECTCUT(4)
        CURRENCY('$')
      NODBCS
      NODBRMLIB
        DD('SYSPRINT','SYSIN','SYSLIB','SYSPUNCH','SYSLIN','SYSADATA','SYSXMLSD','SYSDEBUG')
        DDSQL('')
        DECIMAL( NOCHECKFLOAT FOFLONASGN FOFLONADD NOFOFLONDIV NOFOFLONMULT NOFORCEDSIGN NOTRUNCFLOAT )
      NODECOMP
   +    DEFAULT(IBM ASSIGNABLE NOINITFILL NONCONNECTED LAXQUAL
                DESCRIPTOR DESCLOCATOR DUMMY(ALIGNED) ORDINAL(MIN) NOPADDING
                BYADDR RETURNS(BYADDR) LINKAGE(OPTLINK) NORETCODE
                NOINLINE REORDER NOOVERLAP NONRECURSIVE ALIGNED NULL370
                BIN1ARG PSEUDODUMMY NULLINIT(NULL) NULLSTRADDR NULLSTRPTR(NULL) EVENDEC
                SHORT(HEXADEC) EBCDIC HEXADEC NATIVE NATIVEADDR E(HEXADEC))
        DEPRECATE(
                   BUILTIN()
                   ENTRY()
                   INCLUDE()
                   VARIABLE()
                   STMT()
                 )
        DEPRECATENEXT(
                       BUILTIN()
                       ENTRY()
                       INCLUDE()
                       VARIABLE()
15655-PL5  IBM(R) Enterprise PL/I for z/OS       HELLOW: PROC OPTIONS(MAIN);                    2024.02.20 04:56:54   Page     2
0                      STMT()
                     )
        DISPLAY( WTO )
      NODLLINIT
      NOEXIT
        EXPORTALL
        EXTRN(FULL)
        FILEREF
        FLAG(W)
        FLOAT( NODFP )
        FLOATINMATH(ASIS)
      NOGOFF
      NOGONUMBER
      NOGRAPHIC
        HEADER(SOURCE)
      NOIGNORE
        INCAFTER(PROCESS(""))
      NOINCDIR
        INCLUDE
      NOINITAUTO
      NOINITBASED
      NOINITCTL
      NOINITSTATIC
      NOINSOURCE
      NOINTERRUPT
        JSON( CASE(UPPER) GET(HEEDCASE) TRIMR )
        LANGLVL(OS)
        LIMITS( EXTNAME(7) FIXEDBIN(31,63) FIXEDDEC(15,31) NAME(100) STRING(32K) )
        LINECOUNT(60)
      NOLINEDIR
      NOLIST
        LISTVIEW(SOURCE)
        LP(32)
   +    MACRO
      NOMAP
        MARGINI(' ')
        MARGINS(2,72)
        MAXBRANCH(2000)
        MAXGEN(100000)
        MAXINIT(65536)
        MAXMEM(1048576)
        MAXMSG(W 250)
        MAXNEST( BLOCK(17) DO(17) IF(17) )
        MAXSTATIC(1048576)
        MAXSTMT(4096,8192)
        MAXTEMP(50000)
      NOMDECK
      NOMSGSUMMARY
      NONAME
        NAMES('@#$' '@#$')
        NATLANG(ENU)
   +    NEST
        NOT('^')
      NONULLDATE
        NUMBER
        OBJECT
      NOOFFSET
15655-PL5  IBM(R) Enterprise PL/I for z/OS       HELLOW: PROC OPTIONS(MAIN);                    2024.02.20 04:56:54   Page     3
0       OFFSETSIZE(4)
      NOONSNAP
   +    OPTIMIZE(3)
   +    OPTIONS
        OR('|')
   +    PP( MACRO )
      NOPPCICS
      NOPPINCLUDE
        PPLIST(KEEP)
      NOPPMACRO
      NOPPSQL
      NOPPTRACE
        PRECTYPE(ANS)
        PREFIX(CONVERSION FIXEDOVERFLOW INVALIDOP OVERFLOW
               NOSIZE NOSTRINGRANGE NOSTRINGSIZE NOSUBSCRIPTRANGE
               UNDERFLOW ZERODIVIDE)
      NOPROCEED(S)
        PROCESS(DELETE)
        QUOTE('"')
        REDUCE
      NORENT
        RESEXP
        RESPECT()
        RTCHECK( NONULLPTR )
        RULES(IBM BYNAME COMPLEX CONTROLLED NODECSIZE
              ELSEIF EVENDEC GOTO GLOBAL GLOBALDO
              NOLAXBIF LAXCONV NOLAXCTL NOLAXDCL NOLAXDEF
              LAXENTRY LAXEXPORTS LAXFIELDS
              NOLAXIF LAXINOUT LAXINTERFACE LAXLINK
              LAXMARGINS LAXNESTED LAXOPTIONAL
              LAXPACKAGE LAXPARMS LAXPUNC
              LAXQUAL LAXRETURN
              NOLAXSCALE(LOOSE,ALL) LAXSEMI LAXSTG
              LAXSTMT
              NOLAXSTRZ NOMULTICLOSE MULTIENTRY MULTIEXIT MULTISEMI
              PADDING PROCENDONLY RECURSIVE SELFASSIGN
              UNREF UNREFBASED UNREFCTL UNREFDEFINED
              UNREFENTRY UNREFFILE UNREFSTATIC UNSET YY )
      NOSEMANTIC(S)
      NOSERVICE
   +    SOURCE
        SPILL(512)
        STATIC(SHORT)
      NOSTDSYS
      NOSTMT
      NOSTORAGE
        STRINGOFGRAPHIC(GRAPHIC)
      NOSYNTAX(S)
        SYSPARM( '' )
        SYSTEM(MVS)
      NOTEST
        UNROLL(AUTO)
        USAGE( HEX(SIZE) ROUND(IBM) REGEX(RESET) SUBSTR(STRICT) UNSPEC(IBM) )
        WIDECHAR(BIGENDIAN)
        WINDOW(1950)
        WRITABLE
   +    XINFO( NODEF NOMSG NOSYM NOSYN XML )
15655-PL5  IBM(R) Enterprise PL/I for z/OS       HELLOW: PROC OPTIONS(MAIN);                    2024.02.20 04:56:54   Page     4
0       XML( CASE(UPPER) XMLATTR(APOSTROPHE) )
      NOXREF
15655-PL5  IBM(R) Enterprise PL/I for z/OS       HELLOW: PROC OPTIONS(MAIN);                    2024.02.20 04:56:54   Page     5
0 Compiler Source
0    Line.File LV NT
0       1.0            HELLOW: PROC OPTIONS(MAIN);
        2.0     1            CALL PRINTLN();
        3.0
        4.0     1      PRINTLN: PROCEDURE();
        5.0     2            PUT SKIP LIST('Hello world');
        6.0     2      END PRINTL;
        7.0     1      END;
        8.0
        9.0
       10.0
       11.0
15655-PL5  IBM(R) Enterprise PL/I for z/OS       HELLOW: PROC OPTIONS(MAIN);                    2024.02.20 04:56:54   Page     6
- Compiler Messages
0 Message       Line.File Message Description
0 IBM1316I E       6.0    END label is not a label on any open group.
- File Reference Table
0   File    Included From  Name
0      0                   Z39486.ZDEV.PLI(HELLOW)
- Component    Return Code    Messages (Total/Suppressed)    Time
0 MACRO            0                0  /  0                   0 secs
  Compiler         8                2  /  1                   0 secs
0 End of compilation of HELLOW
``