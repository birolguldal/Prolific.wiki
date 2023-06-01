        LettuceClientConfiguration.LettuceClientConfigurationBuilder lettuceClientConfigurationBuilder =
                LettuceClientConfiguration.builder()
                        .useSsl()
                        .sslContextCustomizer(sslContextBuilder -> {
                            try {
                                sslContextBuilder.trustManager(certificate);
                            } catch (Exception e) {
                                throw new RuntimeException("Error configuring SSL context", e);
                            }
                        });

        LettuceConnectionFactory lettuceConnectionFactory =
                new LettuceConnectionFactory(redisStandaloneConfiguration, lettuceClientConfigurationBuilder.build());
        lettuceConnectionFactory.afterPropertiesSet();

        return lettuceConnectionFactory;
    }