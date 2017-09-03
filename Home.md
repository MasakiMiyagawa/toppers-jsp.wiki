# 0. TOOD
## JSP
- コードのクリーンアップ warning除去
- シリアルドライバ修正 (現状JailhouseにHypercallするのでとりあえず動く)
## Jailhouse
- JSP用ローダの作成(今はapic-demo.binが32bitプロテクトモードになった後強制的に0x100000にjmpする)

# 1. Jailhouse上で実行するToppers JSPの生成
## 1.1 ソースの取得
[ソース]( https://github.com/MasakiMiyagawa/toppers-jsp/tree/feature/jailhouse)
## 1.2 cfg/base/parser.cppにパッチを適用 (ubuntu-14.0.4ltsの時)
[メーリングリスト参照]( https://www.toppers.jp/TOPPERS-USERS/2012-June/003802.html)

パッチは以下。
`
diff --git a/cfg/base/parser.cpp b/cfg/base/parser.cpp
index 8dcfeea..0a629ce 100644
--- a/cfg/base/parser.cpp
+++ b/cfg/base/parser.cpp
@@ -637,8 +637,28 @@ enum Token::tagTokenType Parser::getToken(Token & token, bool allow_space)
             }
         }
 
-        ch = getChar();
-
+	do {
+        	ch = getChar();
+		if (ch == -1) 
+		{
+			if (!fileStack.empty()) 
+			{
+				if (current->stream != &cin)
+					delete current->stream;
+				delete current;
+				current = *fileStack.begin();
+				fileStack.pop_front();
+			} 
+			else 
+			{
+				token.assign("<End of stream>");
+				return (token.type = Token::EOS);
+			}
+		}
+		else
+			break;
+	} while(1);
+	
             //First(whitespaces) is [ \n\t\r/#]
         if( (ch == ' ') || (ch == '\t') || (ch == '\n') || (ch == '\r') || (ch == '/') || (isHeadofLine && ch == '#'))
         {
`


## 1.2 cfgのビルド
$cd toppers-jsp/cfg
$make depend
$make

## 1.3 jsp.binの生成
$cd toppers-jsp
$mkdir OBJ
$cd OBJ
$perl ../configure -C ia32 -S jailhouse
$make depend
$make
※デフォルトのMakefileではgccにプレフィクスi386-pizzafactory-elf-が付加されるので
適切なプレフィクスに修正(TARGET_PREFIX)
$objcopy -O binary jsp jsp.bin

## 1.4 build確認済み環境
Debian 6
perl v5.10.1
gcc 4.4.5 (Debian 4.4.5-8)

# 2. Jailhouse (QEMU+KVM)

## 2.1 ソースの取得
https://github.com/MasakiMiyagawa/jailhouse/tree/feature/jsp-support

## 2.2 QEMU+KVM Guest Linux起動
$./qemu-system-x86_64 -machine q35,kernel_irqchip=split -m 1G -enable-kvm \
        -vnc 133.113.27.94:0 -k ja \
        -smp 4 -device intel-iommu,intremap=on,x-buggy-eim=on \
        -cpu kvm64,-kvm_pv_eoi,-kvm_steal_time,-kvm_asyncpf,-kvmclock,+vmx \
        -drive file=$1,format=qcow2,id=disk,if=none \
        -device ide-hd,drive=disk -serial stdio -serial vc \
        -netdev user,id=net0 -device e1000e,addr=2.0,netdev=net0 \
        -device intel-hda,addr=1b.0 -device hda-duplex

## 2.3 QEMU+KVM Guest Linux上でJailhouseのビルド
$cd jailhouse
$make 
$sudo make install

## 2.2 QEMU+KVM Guest Linux grub.cfg編集とリブート
$ cat /proc/cmdline
BOOT_IMAGE=/boot/vmlinuz-4.10.10 root=UUID=e03072bc-258e-4f4d-ab71-95166596648f ro memmap=70M$0x3b000000 quiet

## 2.3 Jailhouse起動
$ sudo insmod driver/jailhouse.ko
$ sudo jailhouse inable configs/qemu-vm.cell
$ sudo jailhouse cell create configs/jsp-demo.cell

## 2.4 JSPの起動
$ sudo jailhosue cell load 1 jsp.bin -a 0x0
$ sudo jailhouse cell load 1 inmates/demos/x86/apic-demo.bin -a 0xf0000
$ sudo jailhouse cell start 1

## 2.5 jailhouse build確認済み環境
Debian 8 (kernelは4.10.10にリコンパイル)
gcc v4..2 (Debian 4.9.2-10)


