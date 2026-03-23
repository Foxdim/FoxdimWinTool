# FoxDim WinTool

FoxDim WinTool, Windows sistemlerinde performans, güç planı ve bazı pratik sistem ayarlarını tek noktadan yönetmek amacıyla hazırlanmış bir araçtır. Proje, dağıtımı kolaylaştırmak için tek bir kurulum dosyası olan [`setup.bat`](setup.bat) üzerinden çalışacak şekilde tasarlanmıştır.

## Genel Bakış

Bu proje klasik çok dosyalı kurulum yaklaşımı yerine, gömülü içerik barındıran bir kurulum paketi kullanır. [`setup.bat`](setup.bat) dosyası içinde hem uygulama ikonu hem de asıl PowerShell tabanlı uygulama gömülü olarak bulunur. Kurulum sırasında bu içerikler kullanıcı profilindeki uygulama dizinine çıkarılır ve çalıştırılabilir hale getirilir.

Kurulum sonrasında araç:

- Uygulama dosyalarını `%APPDATA%\Foxdim` altına yazar
- Bir başlangıç betiği oluşturur
- Bir GUI başlatma betiği oluşturur
- Masaüstüne bir kısayol ekler
- Gömülü PowerShell uygulamasını çalıştırır

## Öne Çıkan Özellikler

- **Tek dosyalı dağıtım**: Tüm kurulum mantığı [`setup.bat`](setup.bat) içinde bulunur.
- **Gömülü payload yapısı**: PowerShell scripti ve ikon verisi tek paket içinde taşınır.
- **Kolay kurulum**: Ek bağımlılık veya ayrı installer gerektirmez.
- **Masaüstü entegrasyonu**: Otomatik kısayol oluşturur.
- **Windows odaklı yapı**: Batch ve PowerShell birlikte kullanılır.
- **Yönetici yetkisine uygun tasarım**: Sistem seviyesinde ayarlara müdahale edebilmek için gerekli akış hazırlanmıştır.

## Teknik Analiz

### 1. Kurulum modeli

Ana giriş noktası [`setup.bat`](setup.bat) dosyasıdır. Bu dosya:

1. Uygulama dizinini oluşturur
2. Gömülü ikon verisini ayıklar
3. Gömülü PowerShell payload'unu ayıklar
4. Başlatıcı `.bat` dosyalarını üretir
5. Masaüstü kısayolu oluşturur
6. Kurulum sonunda uygulamayı başlatır

Bu yaklaşım özellikle teknik olmayan kullanıcıya tek dosya göndererek kurulum yaptırmak için uygundur.

### 2. Dosya yerleşimi

Kurulum sonrası aşağıdaki yapı hedeflenir:

```text
%APPDATA%\Foxdim
├─ foxWinTool.ps1
├─ foxdim_logo.ico
├─ FoxdimWinToolStartup.bat
└─ FoxdimWinTool.bat
```

Bu yapı, proje dosyalarını kullanıcı profiline taşıyarak merkezi ve tekrar kullanılabilir bir çalışma alanı sağlar.

### 3. Gömülü içerik yaklaşımı

[`setup.bat`](setup.bat) içinde iki önemli bölüm bulunur:

- `:ICON:` → Base64 formatında ikon verisi
- `:PAYLOAD:` → Base64 formatında PowerShell uygulama içeriği

Batch dosyası, PowerShell komutlarıyla bu verileri çözerek fiziksel dosyalara dönüştürür. Bu yöntem sayesinde ek dağıtım dosyalarına ihtiyaç kalmaz.

### 4. PowerShell tarafı

Gömülü PowerShell scriptinden görülebildiği kadarıyla proje şu alanlara odaklanıyor:

- Yönetici yetkisi kontrolü
- Gerekirse yönetici olarak yeniden başlatma
- Uygulama yapılandırmasının `%APPDATA%` altında tutulması
- Güç planı ve performans parametreleriyle çalışma
- Windows sistem ayarlarını merkezi şekilde yönetme

Script içerisinde güç planlarıyla ilişkili GUID değerlerinin bulunması, aracın özellikle enerji planları, frekans ayarları veya performans profilleri üzerinde işlem yaptığını gösteriyor.

## Kullanım

1. [`setup.bat`](setup.bat) dosyasını çalıştırın.
2. Kurulum tamamlandıktan sonra masaüstünde oluşan kısayolu kullanın.
3. Araç gerektiğinde PowerShell üzerinden ilgili sistem ayarlarını uygular.

## Gereksinimler

- Windows işletim sistemi
- PowerShell desteği
- Kullanıcı profilinde `%APPDATA%` yazma izni
- Bazı işlemler için yönetici yetkisi

## Güvenlik Notu

Bu araç sistem ayarlarına müdahale edebilecek komutlar içerdiğinden, çalıştırmadan önce içeriğinin incelenmesi önerilir. Özellikle kurulum mantığı [`setup.bat`](setup.bat) içinde gömülü PowerShell verisi taşıdığı için, güvenli kullanım açısından kaynak kodun doğrulanması önemlidir.

## Projenin Güçlü Yönleri

- Dağıtımı son derece kolay
- Windows ortamına uygun pratik kurulum akışı
- Tek dosya ile kurulum ve başlatma
- Kullanıcı dostu masaüstü kısayol desteği

## Geliştirme İçin Öneriler

Projeyi daha sürdürülebilir hale getirmek için aşağıdaki iyileştirmeler düşünülebilir:

- Gömülü PowerShell scriptinin ayrı bir kaynak dosyada da tutulması
- Sürüm bilgisi eklenmesi
- Değiştirilen sistem ayarlarının belgelenmesi
- Geri alma / varsayılan ayarlara dönme seçeneği eklenmesi
- Loglama mekanizması eklenmesi
- Daha ayrıntılı hata mesajları sağlanması

## Depo İçeriği

Şu anda depoda görünen ana dosya:

- [`setup.bat`](setup.bat): Kurulum, çıkarma ve ilk başlatma işlemlerini yapan tek dağıtım dosyası

## Lisans

Bu depo için henüz açık bir lisans bilgisi görünmüyor. Yayınlamadan önce uygun bir lisans dosyası eklenmesi önerilir.
