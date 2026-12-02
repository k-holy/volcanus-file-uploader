# Volcanus_FileUploader

[![Latest Stable Version](https://poser.pugx.org/volcanus/file-uploader/v/stable.png)](https://packagist.org/packages/volcanus/file-uploader)
[![Continuous Integration](https://github.com/k-holy/volcanus-file-uploader/actions/workflows/ci.yml/badge.svg)](https://github.com/k-holy/volcanus-file-uploader/actions/workflows/ci.yml)

アップロードファイルの検証と移動を行うためのPHPクラスライブラリです。

## 対応環境

* PHP 8.3以降（8.3 / 8.4 / 8.5 で動作確認）
* 拡張モジュール: bcmath, ctype, exif, fileinfo, gmp, mbstring
* PSR-7 (psr/http-message 1.x / 2.x) または Symfony HttpFoundation のアップロードファイルにも対応
