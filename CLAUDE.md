# GNSS 精密数据与产品下载项目

## 项目概述
- 统一管理 GNSS 精密产品（轨道、钟差、相位偏差等）的下载与归档
- 主要数据源：武汉大学 IGS 服务器 `ftp://igs.gnsswhu.cn`
- 下游项目：`F:\LeoSingle\csp3`（GNSS+LEO 融合）、`F:\LeoSingle\oi`（LEO 仿真）等

## 语言与风格
- 始终使用简体中文回复
- 常规文件修改不需要征求用户意见，直接改即可

## 数据源

### 主服务器：ftp://igs.gnsswhu.cn

| 路径 | 内容 | 产品类型 |
|------|------|---------|
| `/pub/gps/products/{GPS周}/` | IGS 多分析中心产品（COD、GRG、WUM 等） | FIN（最终，延迟 ~2 周） |
| `/pub/whu/phasebias/{年}/orbit/` | WUM MGX 轨道（RAP + FIN） | RAP 更完整 |
| `/pub/whu/phasebias/{年}/clock/` | WUM MGX 钟差（RAP + FIN） | RAP 更完整 |
| `/pub/whu/phasebias/{年}/bias/` | WUM 相位偏差（DCB、OSB） | — |
| `/pub/whu/MGEX/{GPS周}/` | WUM-COD 联合产品（纯 GPS ORB） | FIN + RAP |

### WUM 产品文件命名规则

| 产品 | 文件名模式 | 说明 |
|------|-----------|------|
| MGX FIN 轨道 | `WUM0MGXFIN_{DDD}0000_01D_05M_ORB.SP3.gz` | 5min, IGS20, 多 GNSS |
| MGX RAP 轨道 | `WUM0MGXRAP_{DDD}0000_01D_05M_ORB.SP3.gz` | 5min, IGS20, 多 GNSS |
| MGX FIN 钟差 | `WUM0MGXFIN_{DDD}0000_01D_30S_CLK.CLK.gz` | 30s, RINEX 3.0 |
| MGX RAP 钟差 | `WUM0MGXRAP_{DDD}0000_01D_30S_CLK.CLK.gz` | 30s, RINEX 3.0 |
| MGX FIN OSB | `WUM0MGXFIN_{DDD}0000_01D_30S_OSB.BIA.gz` | 30s, 相位偏差 |
| MGX FIN ATT | `WUM0MGXFIN_{DDD}0000_01D_30S_ATT.OBX.gz` | 30s, 姿态 |
| MGX FIN ERP | `WUM0MGXFIN_{DDD}0000_01D_01D_ERP.ERP.gz` | 日解, 地球自转参数 |

> `{DDD}` = 年积日（3 位，如 166、348）
> RAP（快速）发布延迟 ~1 天，FIN（最终）发布延迟 ~2 周
> WUM MGX 包含 GPS + GLONASS + Galileo + BDS + QZSS，BDS 覆盖最全

### 其他分析中心（备选）

| 中心代码 | 分析中心 | 特点 |
|---------|---------|------|
| COD | AIUB (瑞士) | 多 GNSS，产品齐全 |
| GRG | CNES/CLS (法国) | 多 GNSS |
| GFZ | GFZ (德国) | 多 GNSS，有 MGX 产品 |
| ESA | ESA (欧洲) | 多 GNSS |
| IGS | IGS 联合解 | 15min ORB，精度最高 |

---

## 下载方法

### 网络配置（重要踩坑）

```
# FTP 直连：不需要代理，直接访问
curl -s -O "ftp://igs.gnsswhu.cn/pub/..."

# HTTPS/HTTP：需要代理（ socks5://127.0.0.1:7890 ），且经常 SSL 握手失败
# 不要用 HTTPS 方式访问 gnsswhu.cn

# Git push：需要代理 + openssl 后端
git config http.proxy http://127.0.0.1:7890
git config https.proxy http://127.0.0.1:7890
git config --global http.sslBackend openssl
```

### 下载命令模板

```bash
# 单文件下载
curl -s -O "ftp://igs.gnsswhu.cn/pub/gps/products/{GPS周}/WUM0MGXFIN_{DDD}0000_01D_05M_ORB.SP3.gz"

# 批量下载某天的 ORB + CLK
for doy in 166 167 168 169; do
  curl -s -O "ftp://igs.gnsswhu.cn/pub/whu/phasebias/2025/orbit/WUM0MGXRAP_2025${doy}0000_01D_05M_ORB.SP3.gz"
  curl -s -O "ftp://igs.gnsswhu.cn/pub/whu/phasebias/2025/clock/WUM0MGXRAP_2025${doy}0000_01D_30S_CLK.CLK.gz"
done

# 解压
gzip -d *.gz

# 先检查文件是否存在再下载（避免 550 错误）
curl -s "ftp://igs.gnsswhu.cn/pub/gps/products/2371/" | grep "WUM0MGX"
```

### 路径选择策略

1. **优先用 FIN**（精度略优，但延迟 2 周）
2. FIN 未发布时用 RAP：
   - 先查 `/pub/gps/products/{GPS周}/` → 有就用这个
   - 如果 RAP ORB 缺失（如 DOY 169 曾遇到），去 `/pub/whu/phasebias/{年}/orbit/` 找
   - `/pub/whu/phasebias/` 的 RAP 产品比 `/pub/gps/products/` 更完整
3. CLK 文件通常不缺失，两个路径都有

---

## 常用计算

### GPS 周号
```matlab
% MATLAB
gps_ep = datetime(1980, 1, 6);  % GPS 起始历元
mjd = datenum(t) - datenum(1858, 11, 17);
gps_week = floor((mjd - 44244) / 7);
```

```
% Bash (需 caljd 或查表)
# 简单映射：GPS 周 = floor((MJD - 44244) / 7)
# MJD(Jan 1, 2025) = 60660 → GPS 周 = floor((60660-44244)/7) = 2345
# DOY = days since Jan 1 + 1
```

### 年积日 (DOY)
```matlab
doy = days(t - datetime(year(t), 1, 1)) + 1;
```

### 文件名中的日期
- `20251660000` → 2025 年 DOY 166，00:00:00 GPST
- GPS 周从周日开始：周日=DOY x，周一=DOY x+1，...

---

## 目录结构（建议）

```
F:\LeoSingle\gnssdata\
├── CLAUDE.md
├── download.sh               # 下载脚本（bash）
│
├── 2023/                     # 按年归档
│   └── 348/                  # 按年积日归档
│       ├── WUM0MGXFIN_20233480000_01D_05M_ORB.SP3
│       └── WUM0MGXFIN_20233480000_01D_30S_CLK.CLK
│
├── 2025/
│   ├── 166/
│   ├── 167/
│   ├── 168/
│   └── 169/
│       ├── WUM0MGXRAP_20251690000_01D_05M_ORB.SP3
│       └── WUM0MGXRAP_20251690000_01D_30S_CLK.CLK
│
└── log/                      # 下载日志
    └── download_YYYYMMDD.txt
```

---

## 注意事项

### 数据完整性检查
- 下载前先 `curl -s` 列出目录，grep 确认文件存在
- ORB 文件通常 ~900KB (gz) / ~2MB (解压)，CLK 通常 ~3.3MB (gz) / ~19MB (解压)
- 如果文件大小异常小（如 0 字节），说明下载失败，需重试

### 产品对比（WUM FIN vs RAP）
| 对比项 | FIN | RAP |
|--------|-----|-----|
| 精度（轨道） | ~2.5 cm | ~2.5 cm |
| 精度（钟差） | ~75 ps | ~75 ps |
| 发布延迟 | ~2 周 | ~1 天 |
| 卫星覆盖 | 相同 | 相同 |
| 对仿真的影响 | 无 | 无 |

### 钟差单位
- CLK 文件：秒（如 `0.163940917820E-03`）
- SP3 文件：微秒（如 `163.940918`）
- 换算：CLK 值 × 10⁶ = SP3 值

### 时间系统
- 所有产品时间为 GPST
- GPS-UTC 闰秒：18（2023-2025）
