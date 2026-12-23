# Bakteriyel Genom Verileri Kullanılarak Farklı De Novo Genome Assembly Algoritmalarının Karşılaştırılması

**Comparative Analysis of De Novo Genome Assembly Algorithms Using Bacterial Genome Data**

**Hazırlayan:** Mehmet Ali Yavuz

## 1. Proje Hakkında

Bu proje, bakteriyel genomlara ait kısa okumalı (short-read) dizileme verileri kullanılarak farklı de novo genom birleştirme algoritmalarının performanslarının karşılaştırılması amacıyla gerçekleştirilmiştir.

Çalışmada dört farklı bakteriye ait Illumina paired-end dizileme verileri kullanılmış; SPAdes, MEGAHIT, Velvet ve SKESA algoritmaları genom birleştirme kalitesi, referans genomla uyumluluk, çalışma süresi ve bellek tüketimi açısından değerlendirilmiştir.

Ayrıca SPAdes algoritmasında farklı k-mer uzunluklarının genom birleştirme performansı üzerindeki etkileri incelenmiştir.

## 2. Projenin Amaçları

- Farklı de novo genom birleştirme algoritmalarının karşılaştırılması.
- Dizileme verilerinin kalite kontrolü ve filtrelenmesi.
- Dizileme derinliğinin (sequencing coverage) standardize edilmesi.
- Genom birleştirme kalitesinin referans bağımlı ve referans bağımsız metriklerle değerlendirilmesi.
- K-mer uzunluğunun assembly kalitesi üzerindeki etkisinin araştırılması.
- Algoritmaların hesaplama süresi ve bellek gereksinimlerinin karşılaştırılması.
- Tekrarlanabilir bir biyoinformatik analiz iş akışının oluşturulması.

## 3. Kullanılan Veri Setleri

Dizileme verileri NCBI Sequence Read Archive (SRA) veri tabanından elde edilmiştir.

| Organizma | Suş / Köken | SRA Accession | Referans genom |
|---|---|---|---|
| *Bacillus subtilis* | 168 | SRR40739220 | NC_000964.3 |
| *Escherichia coli* | K-12 MG1655 | SRR40833085 | NC_000913.3 |
| *Corynebacterium glutamicum* | ATCC 13032 kökenli C1* evo3 | ERR13191073 | NZ_CP017995.1 |
| *Lactococcus cremoris* | MG1363 ile ilişkili veri seti | SRR13038022 | NC_009004.1 |

Tüm veri setleri Illumina paired-end dizileme verilerinden oluşmaktadır.

Veri setleri başlangıçta yaklaşık 50× dizileme derinliği hedeflenerek alt örneklemeye tabi tutulmuştur.

## 4. Kullanılan Biyoinformatik Araçlar

| Yazılım | Versiyon | Kullanım amacı |
|---|---|---|
| SRA Toolkit | 3.0.3 | Dizileme verilerinin indirilmesi |
| FastQC | 0.12.1 | Ham veri kalite kontrolü |
| fastp | 0.23.4 | Kalite filtreleme ve adaptör temizliği |
| MultiQC | 1.35 | Kalite kontrol sonuçlarının özetlenmesi |
| Seqtk | — | Dizileme derinliğinin düzenlenmesi |
| SPAdes | 3.15.5 | De novo genome assembly |
| MEGAHIT | 1.2.9 | De novo genome assembly |
| Velvet | 1.2.09 | De novo genome assembly |
| SKESA | 2.4.0 | De novo genome assembly |
| QUAST | 5.2.0 | Assembly kalite değerlendirmesi |
| Python | — | Veri analizi ve görselleştirme |

Analizlerde ayrıca Pandas, NumPy, Matplotlib ve Biopython kütüphanelerinden yararlanılmıştır.

## 5. Analiz İş Akışı

```text
NCBI SRA veri setlerinin araştırılması
                 |
                 v
        Veri seti seçimi
                 |
                 v
       FASTQ verilerinin indirilmesi
                 |
                 v
         FastQC kalite kontrolü
                 |
                 v
         fastp kalite filtreleme
                 |
                 v
      Seqtk ile yaklaşık 50x coverage
                 |
                 v
     De Novo Genome Assembly
                 |
    +------------+------------+
    |            |            |
 SPAdes       MEGAHIT      Velvet / SKESA
    |
    v
 K-mer optimizasyon deneyleri
    |
    v
 QUAST kalite değerlendirmesi
    |
    v
 Referans genom karşılaştırması
    |
    v
 İstatistiksel analiz ve görselleştirme
```

## 6. Deneysel Tasarım

Çalışma iki temel deney grubundan oluşmaktadır.

### 6.1. Algoritma Karşılaştırması

Dört farklı bakteriyel genom, dört farklı assembly algoritması kullanılarak birleştirilmiştir.

| Organizma | SPAdes | MEGAHIT | Velvet | SKESA |
|---|---|---|---|---|
| *B. subtilis* | ✓ | ✓ | ✓ | ✓ |
| *E. coli* | ✓ | ✓ | ✓ | ✓ |
| *C. glutamicum* | ✓ | ✓ | ✓ | ✓ |
| *L. cremoris* | ✓ | ✓ | ✓ | ✓ |

**Toplam: 16 assembly analizi.**

### 6.2. K-mer Optimizasyonu

SPAdes algoritması kullanılarak dört farklı k-mer uzunluğu değerlendirilmiştir.

- k = 21
- k = 33
- k = 55
- k = 77

Elde edilen sonuçlar SPAdes'in varsayılan Multi-k yaklaşımıyla karşılaştırılmıştır. Multi-k sonuçları algoritma karşılaştırması deneylerinden alınmıştır.

| Deney grubu | Assembly sayısı |
|---|---:|
| Algoritma karşılaştırması | 16 |
| Tekil k-mer deneyleri | 16 |
| **Toplam bağımsız assembly çalıştırması** | **32** |

## 7. Değerlendirme Metrikleri

### 7.1. Referans Bağımsız Metrikler

- Contig sayısı
- En büyük contig uzunluğu
- Toplam assembly uzunluğu
- GC içeriği
- N50 ve N90
- L50 ve L90
- auN
- 100 kbp başına belirsiz nükleotit sayısı

### 7.2. Referans Bağımlı Metrikler

- Genome fraction (%)
- NA50
- NGA50
- auNGA
- Misassemblies
- Local misassemblies
- Mismatches per 100 kbp
- Indels per 100 kbp
- Duplication ratio

### 7.3. Hesaplama Performansı

- Toplam çalışma süresi
- Maksimum RAM kullanımı
- CPU kullanım oranı

QUAST değerlendirmelerinde minimum contig uzunluğu 500 bp olarak belirlenmiştir.

## 8. Hesaplama Ortamı

Analizler Google Colaboratory ortamında CPU tabanlı olarak gerçekleştirilmiştir.

| Donanım | Özellik |
|---|---|
| Platform | Google Colaboratory |
| CPU | 2 çekirdek |
| Sistem RAM | Yaklaşık 12 GiB |
| Assembly bellek parametresi | Uygun araçlarda 8 GB |
| İşletim sistemi | Linux |
| GPU | Kullanılmadı |

## 9. Temel Bulgular

### 9.1. Algoritmaların Hesaplama Performansı

Dört bakteriyel veri seti üzerinden hesaplanan ortalama çalışma süresi ve maksimum bellek kullanımı aşağıda verilmiştir.

| Algoritma | Ortalama çalışma süresi (dk) | Ortalama maksimum RAM (MiB) |
|---|---:|---:|
| SPAdes | 25,98 | 1143,81 |
| MEGAHIT | 5,54 | 291,11 |
| Velvet | 2,76 | 546,61 |
| SKESA | 8,25 | 2666,97 |

### 9.2. Algoritmaların Genel Değerlendirmesi

- **SPAdes:** Bazı veri setlerinde yüksek assembly sürekliliği sağlamış, ancak en uzun ortalama çalışma süresine sahip olmuştur.
- **MEGAHIT:** Düşük bellek tüketimi ve kısa çalışma süresiyle öne çıkmıştır. İncelenen veri setlerinde en yüksek ortalama genome fraction değerini sağlamıştır.
- **Velvet:** En kısa ortalama çalışma süresine sahip olmakla birlikte bazı veri setlerinde daha parçalı assembly sonuçları ve daha yüksek referans uyumsuzluğu göstermiştir.
- **SKESA:** Dört veri setinin tamamında en düşük mismatch oranını sağlamıştır. Bununla birlikte en yüksek ortalama bellek tüketimine sahip olmuştur.

### 9.3. K-mer Optimizasyonu Bulguları

K-mer uzunluğunun artırılması genel olarak assembly parçalanmasının azalmasına, N50 değerlerinin yükselmesine ve referans genomla karşılaştırmada mismatch oranlarının düşmesine katkı sağlamıştır.

k = 77 kullanımı, varsayılan Multi-k yaklaşımına kıyasla ortalama yaklaşık %18,4 çalışma süresi tasarrufu sağlamıştır.

Bununla birlikte optimum k-mer uzunluğunun organizmaya ve kullanılan değerlendirme metriğine bağlı olarak değiştiği belirlenmiştir.

## 10. Sonuç Grafikleri

### Algoritmaların N50 Karşılaştırması

![N50 Comparison](figures/General_Assembly_N50.png)

### Çalışma Süresi Karşılaştırması

![Runtime Comparison](figures/General_Assembly_Runtime.png)

### Bellek Tüketimi Karşılaştırması

![RAM Comparison](figures/General_Assembly_RAM.png)

### Referans Genom Kapsama Oranı

![Genome Fraction](figures/Reference_Genome_fraction.png)

### Mismatch Oranlarının Karşılaştırılması

![Mismatch Comparison](figures/Reference_Mismatches.png)

### K-mer Uzunluğunun N50 Üzerindeki Etkisi

![K-mer N50](figures/General_Kmer_N50.png)

## 11. Repository Yapısı

```text
Bacterial-Genome-Assembly-Comparison/
|
|-- assembly/
|   |-- Assembly FASTA dosyalari
|   |-- Algoritma ciktilari
|   +-- K-mer deneyleri
|
|-- quast/
|   |-- Referans bagimsiz raporlar
|   |-- Referans bagimli raporlar
|   +-- Birlesik sonuc tablolari
|
|-- reference/
|   |-- Referans genomlar
|   +-- Veri seti bilgileri
|
|-- figures/
|   +-- Analiz grafikleri
|
|-- logs/
|   +-- Hesaplama performansi kayitlari
|
|-- fastqc/
|   +-- Kalite kontrol ozetleri
|
|-- Jupyter / Colab Notebook (.ipynb)
|
+-- README.md
```

## 12. Temel Sonuç Dosyaları

| Dosya | Açıklama |
|---|---|
| [FINAL_assembly_results.csv](quast/FINAL_assembly_results.csv) | Dört assembly algoritmasının kapsamlı karşılaştırması |
| [FINAL_kmer_results.csv](quast/FINAL_kmer_results.csv) | K-mer optimizasyon sonuçları |
| [FINAL_algorithm_performance_summary.csv](quast/FINAL_algorithm_performance_summary.csv) | Algoritmaların genel performans özeti |
| [all_reference_results.csv](quast/all_reference_results.csv) | 32 assembly çalıştırmasının referans tabanlı sonuçları |

## 13. Projenin Kapsamı

| Analiz çıktısı | Sayı |
|---|---:|
| Bakteriyel veri seti | 4 |
| Assembly algoritması | 4 |
| Algoritma karşılaştırma deneyi | 16 |
| Tekil k-mer deneyi | 16 |
| Toplam assembly çalıştırması | 32 |
| QUAST raporu | 12 |
| Referans genom | 4 |
| Oluşturulan grafik | 82 |

## 14. Analizlerin Tekrarlanabilirliği

Proje kapsamında kullanılan veri indirme, kalite kontrol, filtreleme, alt örnekleme, genom birleştirme, kalite değerlendirme ve görselleştirme kodları repository içerisinde bulunan Jupyter Notebook dosyasında sunulmuştur.

Ham FASTQ dosyaları yüksek depolama gereksinimleri nedeniyle repository içerisine eklenmemiştir. Bu dosyalar belirtilen SRA erişim numaraları kullanılarak NCBI veri tabanından yeniden indirilebilir.

Alt örnekleme işlemlerinde rastgelelik kaynaklı farklılıkları azaltmak amacıyla sabit bir seed değeri (42) kullanılmıştır.

Notebook, Google Colab ve Google Drive tabanlı bir çalışma ortamında geliştirilmiştir. Farklı ortamlarda çalıştırılması için dosya yollarının ve yazılım kurulumlarının uyarlanması gerekebilir.

## 15. Çalışmanın Sınırlılıkları

- Her organizma için bir dizileme veri seti kullanılmıştır.
- Bağımsız deneysel tekrarlar gerçekleştirilmemiştir.
- Hesaplama performansı Google Colab donanım koşullarına bağlıdır.
- K-mer optimizasyonu yalnızca SPAdes algoritması üzerinde gerçekleştirilmiştir.
- Referans genom ile dizilenen örnek arasındaki biyolojik farklılıklar, referans bağımlı değerlendirme metriklerini etkileyebilir.
- *C. glutamicum* için kullanılan referans genomun deneysel örnekle tamamen özdeş olduğu doğrulanmamıştır.
- Referans genom uzunlukları üzerinden yeniden hesaplanan dizileme derinliği *C. glutamicum* için yaklaşık 58×, diğer organizmalar için yaklaşık 49–50× olarak belirlenmiştir.
- N50 gibi süreklilik metrikleri tek başına assembly doğruluğunu göstermek için yeterli değildir.

## 16. Genel Sonuç

Bu çalışma, de novo genom birleştirme algoritmalarının performansının kullanılan organizmaya, dizileme verisinin özelliklerine, algoritmik yaklaşıma ve k-mer parametrelerine bağlı olarak değiştiğini göstermektedir.

İncelenen algoritmalar arasında bütün değerlendirme kriterleri açısından üstünlük sağlayan tek bir algoritma belirlenmemiştir. Bu nedenle assembly algoritması seçiminin araştırmanın amacı, hesaplama kaynakları, genom sürekliliği ve referans uyumluluğu birlikte değerlendirilerek yapılması gerekmektedir.

## 17. Kaynaklar ve Yazılım Bağlantıları

- NCBI SRA: https://www.ncbi.nlm.nih.gov/sra
- NCBI SRA Toolkit: https://github.com/ncbi/sra-tools
- FastQC: https://www.bioinformatics.babraham.ac.uk/projects/fastqc/
- fastp: https://github.com/OpenGene/fastp
- MultiQC: https://github.com/MultiQC/MultiQC
- Seqtk: https://github.com/lh3/seqtk
- SPAdes: https://github.com/ablab/spades
- MEGAHIT: https://github.com/voutcn/megahit
- Velvet: https://github.com/dzerbino/velvet
- SKESA: https://github.com/ncbi/SKESA
- QUAST: https://github.com/ablab/quast

---

**Anahtar Kelimeler:** De Novo Genome Assembly, Bioinformatics, Bacterial Genomics, SPAdes, MEGAHIT, Velvet, SKESA, K-mer Optimization, QUAST, Illumina Sequencing.

**Geliştirici:** Mehmet Ali Yavuz

Bu repository akademik araştırma ve eğitim amacıyla hazırlanmıştır.
