# PHP 8.3のFPMイメージをベースとして使用 (Debian "bookworm"版)
FROM php:8.3-fpm-bookworm

# Debianのパッケージリストを更新し、依存関係をインストール
RUN apt-get update && apt-get install -y --no-install-recommends \
    git \
    bash \
    default-mysql-client \
    libonig-dev \
    libxml2-dev \
    build-essential \
    autoconf \
    libicu-dev \
    libzip-dev \
    unzip \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/*

# PHP拡張機能をインストール
RUN docker-php-ext-install pdo_mysql mbstring xml intl zip
RUN pecl install redis && docker-php-ext-enable redis

# Composerを公式イメージから直接コピー (マルチステージビルド)
COPY --from=composer:2 /usr/bin/composer /usr/bin/composer

# 作業ディレクトリを /var/www/html に設定
WORKDIR /var/www/html

# 権限を設定
RUN chown -R www-data:www-data /var/www/html

# ポート9000を公開
EXPOSE 9000

# デフォルトのコマンドはphp-fpm
CMD ["php-fpm"]
