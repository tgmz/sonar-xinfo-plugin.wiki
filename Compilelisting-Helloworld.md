```
15655-PL5  IBM(R) Enterprise PL/I for z/OS       V5.R3.M0 (Built:20231107)                      2024.02.20 10:37:27   Page     1
-                     Options Specified
0  Install:
0  Command: XINFO(XML),OPTIONS,SOURCE,MACRO,NEST,LIST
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
15655-PL5  IBM(R) Enterprise PL/I for z/OS       HELLOW: PROC OPTIONS(MAIN);                    2024.02.20 10:37:27   Page     2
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
   +    LIST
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
15655-PL5  IBM(R) Enterprise PL/I for z/OS       HELLOW: PROC OPTIONS(MAIN);                    2024.02.20 10:37:27   Page     3
0       OFFSETSIZE(4)
      NOONSNAP
        OPTIMIZE(0)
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
15655-PL5  IBM(R) Enterprise PL/I for z/OS       HELLOW: PROC OPTIONS(MAIN);                    2024.02.20 10:37:27   Page     4
0       XML( CASE(UPPER) XMLATTR(APOSTROPHE) )
      NOXREF
15655-PL5  IBM(R) Enterprise PL/I for z/OS       HELLOW: PROC OPTIONS(MAIN);                    2024.02.20 10:37:27   Page     5
0 Compiler Source
0    Line.File LV NT
0       1.0            HELLOW: PROC OPTIONS(MAIN);
        2.0     1            CALL PRINTLN();
        3.0
        4.0     1      PRINTLN: PROCEDURE();
        5.0     2            PUT SKIP LIST('Hello world');
        6.0     2      END PRINTL;
        7.0     1      END;
15655-PL5  IBM(R) Enterprise PL/I for z/OS       HELLOW: PROC OPTIONS(MAIN);                    2024.02.20 10:37:27   Page     6    
 
 OFFSET OBJECT CODE        LINE#  FILE#    P S E U D O   A S S E M B L Y   L I S T I N G
 
                           Timestamp and Version Information
 000000  F2F0  F2F4                                            =C'2024'           Compiled Year
 000004  F0F2  F2F0                                            =C'0220'           Compiled Date MMDD
 000008  F1F0  F3F7  F2F7                                      =C'103727'         Compiled Time HHMMSS
 00000E  F0F5  F0F3  F0F0                                      =C'050300'         Compiler Version
 
 000014  0038  ****                                            Service String     20220920
                           Timestamp and Version End
 
15655-PL5  IBM(R) Enterprise PL/I for z/OS       HELLOW: PROC OPTIONS(MAIN);                    2024.02.20 10:37:27   Page     7    
 
 OFFSET OBJECT CODE        LINE#  FILE#    P S E U D O   A S S E M B L Y   L I S T I N G
 
 000000                    000001 |        HELLOW     DS       0D
 000000  47F0  F024        000001 |                   B        36(,r15)
 000004  01C3C5C5                                              CEE eyecatcher
 000008  00000098                                              DSA size
 00000C  00000198                                              =A(PPA1-HELLOW)
 000010  47F0  F001        000001 |                   B        1(,r15)
 000014  58F0  C31C        000001 |                   L        r15,796(,r12)
 000018  184E              000001 |                   LR       r4,r14
 00001A  05EF              000001 |                   BALR     r14,r15
 00001C  00000000                                              =F'0'
 000020  A7F4  000C        000001 |                   J        *+24
 000024  90E6  D00C        000001 |                   STM      r14,r6,12(r13)
 000028  58E0  D04C        000001 |                   L        r14,76(,r13)
 00002C  4100  E098        000001 |                   LA       r0,152(,r14)
 000030  5500  C314        000001 |                   CL       r0,788(,r12)
 000034  A724  FFF0        000001 |                   JH       *-32
 000038  58F0  C280        000001 |                   L        r15,640(,r12)
 00003C  90F0  E048        000001 |                   STM      r15,r0,72(r14)
 000040  9210  E000        000001 |                   MVI      0(r14),16
 000044  50D0  E004        000001 |                   ST       r13,4(,r14)
 000048  18DE              000001 |                   LR       r13,r14
 00004A  C030  0000  0017  000001 |                   LARL     r3,F'23'
 000050                    End of Prolog
 
 000050  5860  3000        000000 |                   L        r6,=A(*HELLOW2)(,r3,0)
 000054  1806              000001 |                   LR       r0,r6
 000056  5000  6010        000001 |                   ST       r0,_Pfo_4(,r6,16)
 00005A  185D              000002 |                   LR       r5,r13
 00005C  58F0  3004        000002 |                   L        r15,=A(PRINTLN)(,r3,4)
 000060  0DEF              000002 |                   BASR     r14,r15
 000062                    000007 |        @1L1       DS       0H
 000062  58F0  3008        000007 |                   L        r15,=V(IBMQEFSH)(,r3,8)
 000066  0DEF              000007 |                   BASR     r14,r15
 000068                    000007 |        @1L4       DS       0H
 
 000068                    Start of Epilog
 000068  58D0  D004        000007 |                   L        r13,4(,r13)
 00006C  58E0  D00C        000007 |                   L        r14,12(,r13)
 000070  9826  D01C        000007 |                   LM       r2,r6,28(r13)
 000074  051E              000007 |                   BALR     r1,r14
 000076  0707              000007 |                   NOPR     7
 
 000078                    Start of Literals
 000078  00000000                                              =A(*HELLOW2)
 00007C  000000D8                                              =A(PRINTLN)
 000080  00000000                                              =V(IBMQEFSH)
 000084                    End of Literals
 
                           ***   General purpose registers used: 1101111000001111
                           ***   Floating point  registers used: 1111111100000000
                           ***   Size of register spill area: 512(max) 0(used)
                           ***   Size of dynamic storage: 152
                           ***   Size of executable code: 120
                           ***   CSECT Offset: 80 : 0x50
 
15655-PL5  IBM(R) Enterprise PL/I for z/OS       HELLOW: PROC OPTIONS(MAIN);                    2024.02.20 10:37:27   Page     8    
 
 OFFSET OBJECT CODE        LINE#  FILE#    P S E U D O   A S S E M B L Y   L I S T I N G
 
 000000                    000004 |        PRINTLN    DS       0D
 000000  47F0  F024        000004 |                   B        36(,r15)
 000004  01C3C5C5                                              CEE eyecatcher
 000008  00000118                                              DSA size
 00000C  00000150                                              =A(PPA1-PRINTLN)
 000010  47F0  F001        000004 |                   B        1(,r15)
 000014  58F0  C31C        000004 |                   L        r15,796(,r12)
 000018  184E              000004 |                   LR       r4,r14
 00001A  05EF              000004 |                   BALR     r14,r15
 00001C  00000000                                              =F'0'
 000020  A7F4  000C        000004 |                   J        *+24
 000024  90E7  D00C        000004 |                   STM      r14,r7,12(r13)
 000028  58E0  D04C        000004 |                   L        r14,76(,r13)
 00002C  4100  E118        000004 |                   LA       r0,280(,r14)
 000030  5500  C314        000004 |                   CL       r0,788(,r12)
 000034  A724  FFF0        000004 |                   JH       *-32
 000038  58F0  C280        000004 |                   L        r15,640(,r12)
 00003C  90F0  E048        000004 |                   STM      r15,r0,72(r14)
 000040  9210  E000        000004 |                   MVI      0(r14),16
 000044  50D0  E004        000004 |                   ST       r13,4(,r14)
 000048  18DE              000004 |                   LR       r13,r14
 00004A  C030  0000  004B  000004 |                   LARL     r3,F'75'
 000050                    End of Prolog
 
 000050  5860  3000        000000 |                   L        r6,=A(*HELLOW2)(,r3,0)
 000054  C070  0000  004E  000000 |                   LARL     r7,F'78'
 00005A  4100  D0A0        000005 |                   LA       r0,_temp1(,r13,160)
 00005E  5000  D110        000005 |                   ST       r0,_temp2(,r13,272)
 000062  E544  D0CC  4A48  000005 |                   MVHHI    _temp1(r13,204),H'19016'
 000068  9202  D0D3        000005 |                   MVI      _temp1(r13,211),2
 00006C  5800  6004        000005 |                   L        r0,SYSPRINT(,r6,4)
 000070  5000  D10C        000005 |                   ST       r0,_temp2(,r13,268)
 000074  E54C  D0A0  0001  000005 |                   MVHI     _temp1(r13,160),H'1'
 00007A  4100  D108        000005 |                   LA       r0,_temp2(,r13,264)
 00007E  58F0  3004        000005 |                   L        r15,=V(IBMQOFNT)(,r3,4)
 000082  4110  D098        000005 |                   LA       r1,#MX_TEMP2(,r13,152)
 000086  5000  D098        000005 |                   ST       r0,#MX_TEMP2(,r13,152)
 00008A  0DEF              000005 |                   BASR     r14,r15
 00008C  4100  6008        000005 |                   LA       r0,_Dsc_000001(,r6,8)
 000090  5000  D0BC        000005 |                   ST       r0,_temp1(,r13,188)
 000094  4100  700C        000005 |                   LA       r0,'..'(,r7,12)
 000098  5000  D0B8        000005 |                   ST       r0,_temp1(,r13,184)
 00009C  4100  7010        000005 |                   LA       r0,'Hello world'(,r7,16)
 0000A0  5000  D0B4        000005 |                   ST       r0,_temp1(,r13,180)
 0000A4  9220  D0CE        000005 |                   MVI      _temp1(r13,206),32
 0000A8  4100  D108        000005 |                   LA       r0,_temp2(,r13,264)
 0000AC  58F0  3008        000005 |                   L        r15,=V(IBMQOFPT)(,r3,8)
 0000B0  4110  D098        000005 |                   LA       r1,#MX_TEMP2(,r13,152)
 0000B4  5000  D098        000005 |                   ST       r0,#MX_TEMP2(,r13,152)
 0000B8  0DEF              000005 |                   BASR     r14,r15
 0000BA  9201  D0CE        000005 |                   MVI      _temp1(r13,206),1
 0000BE  4100  D108        000005 |                   LA       r0,_temp2(,r13,264)
 0000C2  58F0  3008        000005 |                   L        r15,=V(IBMQOFPT)(,r3,8)
 0000C6  4110  D098        000005 |                   LA       r1,#MX_TEMP2(,r13,152)
 0000CA  5000  D098        000005 |                   ST       r0,#MX_TEMP2(,r13,152)
15655-PL5  IBM(R) Enterprise PL/I for z/OS       HELLOW: PROC OPTIONS(MAIN);                    2024.02.20 10:37:27   Page     9    
 
 OFFSET OBJECT CODE        LINE#  FILE#    P S E U D O   A S S E M B L Y   L I S T I N G
 
 0000CE  0DEF              000005 |                   BASR     r14,r15
 0000D0                    000006 |        @2L3       DS       0H
 0000D0                    000006 |        @2L5       DS       0H
 
 0000D0                    Start of Epilog
 0000D0  58D0  D004        000006 |                   L        r13,4(,r13)
 0000D4  58E0  D00C        000006 |                   L        r14,12(,r13)
 0000D8  9827  D01C        000006 |                   LM       r2,r7,28(r13)
 0000DC  051E              000006 |                   BALR     r1,r14
 0000DE  0707              000006 |                   NOPR     7
 
 0000E0                    Start of Literals
 0000E0  00000000                                              =A(*HELLOW2)
 0000E4  00000000                                              =V(IBMQOFNT)
 0000E8  00000000                                              =V(IBMQOFPT)
 0000EC                    End of Literals
 
                           ***   General purpose registers used: 1101101100001111
                           ***   Floating point  registers used: 1111111100000000
                           ***   Size of register spill area: 512(max) 0(used)
                           ***   Size of dynamic storage: 280
                           ***   Size of executable code: 224
                           ***   CSECT Offset: 216 : 0xD8
 
 0001C4  0000  0000                                            
 
                           Constant Area
 000000  0008E2E8 E2D7D9C9 D5E30000 08000000    |..SYSPRINT......|
 000010  C8859393 9640A696 999384               |Hello world     |
15655-PL5  IBM(R) Enterprise PL/I for z/OS       HELLOW: PROC OPTIONS(MAIN);                    2024.02.20 10:37:27   Page    10    
 
 OFFSET OBJECT CODE        LINE#  FILE#    P S E U D O   A S S E M B L Y   L I S T I N G
 
                           PPA1: Entry Point Constants
 000000  1CCEA166                                              =F'483303782'      Flags
 000004  00000220                                              =A(PPA2-HELLOW)
 000008  00000000                                              =F'0'              No PPA3
 00000C  00000000                                              =F'0'              No EPD
 000010  FF800000                                              =F'-8388608'       Register save mask
 000014  00000000                                              =F'0'              Member flags
 000018  90                                                    =AL1(144)          Flags
 000019  000000                                                =AL3(0)            Callee's DSA use/8
 00001C  0040                                                  =H'64'             Flags
 00001E  0012                                                  =H'18'             Offset/2 to CDL
 000020  00000000                                              =F'0'              State variable location
 000024  5000003C                                              =F'1342177340'     CDL function length/2
 000028  FFFFFE68                                              =F'-408'           CDL function EP offset
 00002C  38280000                                              =F'942145536'      CDL prolog
 000030  40080034                                              =F'1074266164'     CDL epilog
 000034  00000000                                              =F'0'              CDL end
 000038  0006  ****                                            AL2(6),C'HELLOW'
                           PPA1 End
 
                           PPA1: Entry Point Constants
 000000  1CCE2166                                              =F'483271014'      Flags
 000004  00000198                                              =A(PPA2-PRINTLN)
 000008  00000000                                              =F'0'              No PPA3
 00000C  00000000                                              =F'0'              No EPD
 000010  FFC00000                                              =F'-4194304'       Register save mask
 000014  00000000                                              =F'0'              Member flags
 000018  90                                                    =AL1(144)          Flags
 000019  000000                                                =AL3(0)            Callee's DSA use/8
 00001C  0040                                                  =H'64'             Flags
 00001E  0012                                                  =H'18'             Offset/2 to CDL
 000020  00000000                                              =F'0'              State variable location
 000024  50000070                                              =F'1342177392'     CDL function length/2
 000028  FFFFFEB0                                              =F'-336'           CDL function EP offset
 00002C  38280000                                              =F'942145536'      CDL prolog
 000030  40080068                                              =F'1074266216'     CDL epilog
 000034  00000000                                              =F'0'              CDL end
 000038  0007  ****                                            AL2(7),C'PRINTLN'
                           PPA1 End
 
                           PPA2: Compile Unit Block
 000000  0B00  3203                                            =F'184562179'      Flags
 000004  FFFF  FD90                                            =A(CEESTART-PPA2)
 000008  0000  0000                                            =F'0'              No PPA4
 00000C  FFFF  FD90                                            =A(TIMESTMP-PPA2)
 000010  0000  0000                                            =F'0'              No primary
 000014  0200  0000                                            =F'33554432'       Flags
                           PPA2 End
15655-PL5  IBM(R) Enterprise PL/I for z/OS       HELLOW: PROC OPTIONS(MAIN);                    2024.02.20 10:37:27   Page    11    
 
                                   E X T E R N A L   S Y M B O L   D I C T I O N A R Y
 
           NAME        TYPE  ID  ADDR    LENGTH            NAME        TYPE  ID  ADDR    LENGTH
 
           *HELLOW1     SD    1 000000   000288            *HELLOW2     SD    2 000000   000028
           HELLOW       LD    0 000050   000001            CEESG011     ER    3 000000         
           IBMQEFSH     ER    4 000000                     IBMQOFNT     ER    5 000000         
           IBMQOFPT     ER    6 000000                     CEESTART     ER    7 000000         
           IBMPOFCX     ER    8 000000                     CEEMAIN      SD    9 000000   00000C
           IBMPINPL     ER   10 000000                     HELLOW       ER   11 000000         
          
15655-PL5  IBM(R) Enterprise PL/I for z/OS       HELLOW: PROC OPTIONS(MAIN);                    2024.02.20 10:37:27   Page    12
- Compiler Messages
0 Message       Line.File Message Description
0 IBM1316I E       6.0    END label is not a label on any open group.
- File Reference Table
0   File    Included From  Name
0      0                   ZXP.ZDEV.PLI(HELLOW)
- Component    Return Code    Messages (Total/Suppressed)    Time
0 MACRO            0                0  /  0                   0 secs
  Compiler         8                2  /  1                   0 secs
0 End of compilation of HELLOW

```