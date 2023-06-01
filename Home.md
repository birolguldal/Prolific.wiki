
SslProvider sslProvider = SslProvider.defaultClientProvider();
        LettuceClientConfiguration.LettuceClientConfigurationBuilder lettuceClientConfigurationBuilder =
                LettuceClientConfiguration.builder()
                        .useSsl()
                        .sslContext(
                                SslContextBuilder.forClient()
                                        .trustManager(certificate)
                                        .sslProvider(sslProvider)
                                        .build()
                        );