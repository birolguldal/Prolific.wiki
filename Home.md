    @Bean
    public SecretManagerServiceClient secretManagerServiceClient() throws IOException {
        return SecretManagerServiceClient.create();
    }

    private X509Certificate loadCertificate(SecretManagerServiceClient secretManagerServiceClient, String secretName) throws IOException {
        SecretVersionName secretVersionName = SecretVersionName.parse(secretName);
        AccessSecretVersionResponse response = secretManagerServiceClient.accessSecretVersion(secretVersionName);
        byte[] certificateBytes = response.getPayload().getData().toByteArray();

        try (InputStream inputStream = new ByteArrayInputStream(certificateBytes)) {
            CertificateFactory factory = CertificateFactory.getInstance("X.509");
            return (X509Certificate) factory.generateCertificate(inputStream);
        } catch (Exception e) {
            throw new IOException("Error loading certificate from Secret Manager", e);
        }
    }

    @Bean
    public RedisConnectionFactory redisConnectionFactory(SecretManagerServiceClient secretManagerServiceClient) throws IOException {
        X509Certificate certificate = loadCertificate(secretManagerServiceClient, sslCertificateSecretName);

        RedisStandaloneConfiguration redisStandaloneConfiguration = new RedisStandaloneConfiguration();
        redisStandaloneConfiguration.setHostName(redisHostName);
        redisStandaloneConfiguration.setPort(redisPort);
        redisStandaloneConfiguration.setPassword(RedisPassword.of(redisPassword));

        LettuceClientConfiguration.LettuceClientConfigurationBuilder lettuceClientConfigurationBuilder =
                LettuceClientConfiguration.builder()
                        .useSsl()
                        .sslContextBuilder()
                        .trustManager(certificate)
                        .and()
                        .build();

        LettuceConnectionFactory lettuceConnectionFactory =
                new LettuceConnectionFactory(redisStandaloneConfiguration, lettuceClientConfigurationBuilder);
        lettuceConnectionFactory.afterPropertiesSet();

        return lettuceConnectionFactory;
    }

    @Bean
    public RedisTemplate<String, Object> redisTemplate(RedisConnectionFactory redisConnectionFactory) {
        RedisTemplate<String, Object> template = new RedisTemplate<>();
        template.setConnectionFactory(redisConnectionFactory);
        template.setKeySerializer(new StringRedisSerializer());
        template.setValueSerializer(new GenericJackson2JsonRedisSerializer());
        template.setHashKeySerializer(new StringRedisSerializer());
        template.setHashValueSerializer(new GenericJackson2JsonRedisSerializer());
        return template;
    }
