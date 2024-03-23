# DBPF Libraries
In the SC4 modding world, code was rarely posted or shared publicly so it was common for creators making a new tool to write their own DBPF library with the functionality they needed. Each library thus has varying amounts of implementation depending on the author's specific need(s). For an explanation on the DBPF file implementation, refer to the SC4D Wiki article [DBPF](https://www.wiki.sc4devotion.com/index.php?title=DBPF). Below is a list of publicly available libraries that I know of:
- [scdbpf (Scala)](https://github.com/memo33/scdbpf)
- [jDBPFX (Java)](https://github.com/memo33/jDBPFX). Derived from [sc4dbpf4j (Java)](https://sourceforge.net/projects/sc4dbpf4j/).
- [godbpf (Go)](https://github.com/marcboudreau/godbpf)
- [dbpf (Python)](https://github.com/fbstj/dbpf)
- [DBPF_Source_Code (PHP)](https://www.wiki.sc4devotion.com/index.php?title=DBPF_Source_Code)
- [sc4 (Javascript)](https://github.com/sebamarynissen/sc4)
- [DBPFSharp (C#)](https://github.com/0xC0000054/DBPFSharp)
- [Simreader (Java)](https://github.com/Redned235/SimReader)
- [dbpf-d (D)](https://github.com/chances/dbpf-d)
- [dbpf_reader (C)](https://github.com/ytaa/dbpf_reader)

# QFS/RefPack/LZ77 Compression Libraries
DBPF files use QFS compression (also called RefPack), an LZ77/LZSS compression format, for many of their subfiles. This is a propriarity format used in many EA games of this time period, and the exact implementation details can vary for different games. Refer to the Niotso Wiki article [RefPack](http://wiki.niotso.org/RefPack) for an overview of this format, and the SC4D Wiki article [DBPF Compression](https://www.wiki.sc4devotion.com/index.php?title=DBPF_Compression) for the specific details of this algorithm as implemented in SC4. 

Below is a list of all QFS implementations I know of. Many are included as part of the DBPF libraries listed above. Again, due to the independent/decentralized nature of the historical SC4 modding community, many tool authors have created their own implementations with only the features they needed.
## Standalone Code Libraries
| Library  | Compression | Decompression | 
| :---: | :---: | :---: |
| [jDBPFX (Java)](https://github.com/memo33/jDBPFX/blob/master/src/jdbpfx/util/DBPFPackager.java) | ✔ | ✔ |
| [scdbpf (Scala)](https://github.com/memo33/scdbpf/blob/master/src/main/scala/scdbpf/internal/QfsCompression.scala) | ✔ | ✔ |
| [SC4Parser (C#)](https://github.com/Killeroo/SC4Parser/blob/master/SC4Parser/Compression/QFS.cs) | ❌ | ✔ |
| [dbpf (C)](https://github.com/fbstj/dbpf/blob/c/qfs.c) | ❌ | ✔ |
| [SC4Mapper 2013 (C)](https://github.com/wouanagaine/SC4Mapper-2013/blob/master/Modules/qfs.c) | ✔ | ✔ |
| [Sc4D Wiki (PHP)](https://www.wiki.sc4devotion.com/index.php?title=DBPF_Source_Code) | ❌ | ✔ |
| [godbpf (Go)](https://github.com/marcboudreau/godbpf/blob/master/qfs/qfs.go) | ✔ | ✔ |
| [RefPack (C++)](http://wiki.niotso.org/RefPack#Naming%20Notes) | ✔ | ✔ |
| [dbpf (C++)](http://www.moreawesomethanyou.com/smf/index.php/topic,8279.0.html) | ✔ | ✔ |
| [DBPFSharp (C#)](https://github.com/0xC0000054/DBPFSharp/blob/main/src/DBPFSharp/QfsCompression.cs) | ✔ | ✔ |
| [Simreader (Java)](https://github.com/Redned235/SimReader) | ❌ | ✔ |

## Included in Tools
| Library | Compression | Decompression | Notes |
| :---: | :---: | :---: | :---: |
| [FSHLib (C#)](https://community.simtropolis.com/files/file/35279-fsh-converter-tool/) | ✔ | ✔ |
| [FSHDatIO (C#)](https://github.com/0xC0000054/FshDatIO) | ✔ | ✔ |

# Unknown Libraries
Based on the number of SC4 modding tools available, there are probably a half dozen or so more DBPF/QFS implementations not accounted for in the lists above, but their source is hidden; either the authors are no longer active in the community or the source code was lost. As new implementations are found they will be added to these lists.