Welcome to the simple-board-02 wiki!

프로젝트 구조

```
📦simple-board-02
 ┃ 
 ┣ 📂discovery
 ┃ ┣ 📂.gradle
 ┃ ┃ ┗ 📂8.0
 ┃ ┃
 ┃ ┣ 📂server-eureka
 ┃ ┃ ┣ 📂build
 ┃ ┃ ┃
 ┃ ┃ ┣ 📂src
 ┃ ┃ ┃ ┗ 📂main
 ┃ ┃ ┃   ┣ 📂java
 ┃ ┃ ┃   ┃ ┗ 📂kim.zhyun.eureka
 ┃ ┃ ┃   ┃   ┗ 📜EurekaApplication.java
 ┃ ┃ ┃   ┃
 ┃ ┃ ┃   ┗ 📂resources
 ┃ ┃ ┃     ┗ 📜application.yml
 ┃ ┃ ┃
 ┃ ┃ ┗ 📜build.gradle
 ┃ ┃
 ┃ ┃
 ┃ ┣ 📂server-gateway
 ┃ ┃ ┣ 📂build
 ┃ ┃ ┃
 ┃ ┃ ┣ 📂src
 ┃ ┃ ┃ ┣ 📂main
 ┃ ┃ ┃ ┃ ┣ 📂java
 ┃ ┃ ┃ ┃ ┃ ┗ 📂kim.zhyun.gateway
 ┃ ┃ ┃ ┃ ┃   ┗ 📜GatewayApplication.java
 ┃ ┃ ┃ ┃ ┃
 ┃ ┃ ┃ ┃ ┗ 📂resources
 ┃ ┃ ┃ ┃   ┗ 📜application.yml
 ┃ ┃ ┃ ┃
 ┃ ┃ ┃ ┗ 📂test
 ┃ ┃ ┃   ┗ 📜gateway.http
 ┃ ┃ ┃
 ┃ ┃ ┗ 📜build.gradle
 ┃ ┃
 ┃ ┣ 📜.gitignore
 ┃ ┣ 📜build.gradle
 ┃ ┗ 📜settings.gradle
 ┃ 
 ┃ 
 ┣ 📂simpleBoard02
 ┃ ┣ 📂.gradle
 ┃ ┃ ┗ 📂8.5
 ┃ ┃
 ┃ ┣ 📂a-common-jwt
 ┃ ┃ ┣ 📂build
 ┃ ┃ ┃
 ┃ ┃ ┣ 📂src
 ┃ ┃ ┃ ┗ 📂main
 ┃ ┃ ┃   ┗ 📂java
 ┃ ┃ ┃     ┗ 📂kim.zhyun.jwt
 ┃ ┃ ┃       ┣ 📂data
 ┃ ┃ ┃       ┃ ┣ 📜JwtConstants.java
 ┃ ┃ ┃       ┃ ┣ 📜JwtResponseMessage.java
 ┃ ┃ ┃       ┃ ┣ 📜JwtUserDto.java
 ┃ ┃ ┃       ┃ ┗ 📜JwtUserInfo.java
 ┃ ┃ ┃       ┃
 ┃ ┃ ┃       ┣ 📂filter
 ┃ ┃ ┃       ┃ ┗ 📜JwtFilter.java
 ┃ ┃ ┃       ┃
 ┃ ┃ ┃       ┣ 📂provider
 ┃ ┃ ┃       ┃ ┗ 📜JwtProvider.java
 ┃ ┃ ┃       ┃
 ┃ ┃ ┃       ┣ 📂repository
 ┃ ┃ ┃       ┃ ┗ 📜JwtUserInfoRepository.java
 ┃ ┃ ┃       ┃
 ┃ ┃ ┃       ┣ 📂storage
 ┃ ┃ ┃       ┃ ┗ 📜JwtLogoutStorage.java
 ┃ ┃ ┃       ┃
 ┃ ┃ ┃       ┣ 📂util
 ┃ ┃ ┃       ┃ ┗ 📜TimeUnitUtil.java
 ┃ ┃ ┃       ┃
 ┃ ┃ ┃       ┗ 📜JwtApplication.java
 ┃ ┃ ┃      
 ┃ ┃ ┃   
 ┃ ┃ ┗📜build.gradle
 ┃ ┃
 ┃ ┃
 ┃ ┣ 📂b-server-user
 ┃ ┃ ┣ 📂build
 ┃ ┃ ┃
 ┃ ┃ ┣ 📂src
 ┃ ┃ ┃ ┣ 📂main
 ┃ ┃ ┃ ┃ ┣ 📂java
 ┃ ┃ ┃ ┃ ┃ ┗ 📂kim.zhyun.serveruser
 ┃ ┃ ┃ ┃ ┃   ┣ 📂advice
 ┃ ┃ ┃ ┃ ┃   ┃ ┣ 📜GlobalAdvice.java
 ┃ ┃ ┃ ┃ ┃   ┃ ┣ 📜MailAuthException.java
 ┃ ┃ ┃ ┃ ┃   ┃ ┣ 📜MemberException.java
 ┃ ┃ ┃ ┃ ┃   ┃ ┗ 📜SignUpException.java
 ┃ ┃ ┃ ┃ ┃   ┃ 
 ┃ ┃ ┃ ┃ ┃   ┣ 📂client
 ┃ ┃ ┃ ┃ ┃   ┃ ┗ 📜ArticleClient.java
 ┃ ┃ ┃ ┃ ┃   ┃ 
 ┃ ┃ ┃ ┃ ┃   ┣ 📂config
 ┃ ┃ ┃ ┃ ┃   ┃ ┣ 📜EncoderConfig.java
 ┃ ┃ ┃ ┃ ┃   ┃ ┣ 📜FeignConfig.java
 ┃ ┃ ┃ ┃ ┃   ┃ ┣ 📜JpaConfig.java
 ┃ ┃ ┃ ┃ ┃   ┃ ┣ 📜MailConfig.java
 ┃ ┃ ┃ ┃ ┃   ┃ ┣ 📜RedisConfig.java
 ┃ ┃ ┃ ┃ ┃   ┃ ┣ 📜SchedulerConfig.java
 ┃ ┃ ┃ ┃ ┃   ┃ ┣ 📜SecurityAuthenticationManager.java
 ┃ ┃ ┃ ┃ ┃   ┃ ┗ 📜SecurityConfig.java
 ┃ ┃ ┃ ┃ ┃   ┃ 
 ┃ ┃ ┃ ┃ ┃   ┣ 📂controller
 ┃ ┃ ┃ ┃ ┃   ┃ ┣ 📜CheckController.java
 ┃ ┃ ┃ ┃ ┃   ┃ ┣ 📜MemberController.java
 ┃ ┃ ┃ ┃ ┃   ┃ ┗ 📜SignController.java
 ┃ ┃ ┃ ┃ ┃   ┃ 
 ┃ ┃ ┃ ┃ ┃   ┣ 📂data
 ┃ ┃ ┃ ┃ ┃   ┃ ┣ 📂entity
 ┃ ┃ ┃ ┃ ┃   ┃ ┃ ┣ 📜Role.java
 ┃ ┃ ┃ ┃ ┃   ┃ ┃ ┣ 📜SessionUser.java
 ┃ ┃ ┃ ┃ ┃   ┃ ┃ ┗ 📜User.java
 ┃ ┃ ┃ ┃ ┃   ┃ ┃
 ┃ ┃ ┃ ┃ ┃   ┃ ┣ 📂message
 ┃ ┃ ┃ ┃ ┃   ┃ ┃ ┣ 📜ExceptionMessage.java
 ┃ ┃ ┃ ┃ ┃   ┃ ┃ ┗ 📜ResponseMessage.java
 ┃ ┃ ┃ ┃ ┃   ┃ ┃
 ┃ ┃ ┃ ┃ ┃   ┃ ┣ 📂response
 ┃ ┃ ┃ ┃ ┃   ┃ ┃ ┣ 📜ApiResponse.java
 ┃ ┃ ┃ ┃ ┃   ┃ ┃ ┣ 📜UserResponse.java
 ┃ ┃ ┃ ┃ ┃   ┃ ┃ ┗ 📜ValidExceptionResponse.java
 ┃ ┃ ┃ ┃ ┃   ┃ ┃
 ┃ ┃ ┃ ┃ ┃   ┃ ┣ 📂type
 ┃ ┃ ┃ ┃ ┃   ┃ ┃ ┗ 📜RoleType.java
 ┃ ┃ ┃ ┃ ┃   ┃ ┃
 ┃ ┃ ┃ ┃ ┃   ┃ ┣ 📜EmailAuthCodeRequest.java
 ┃ ┃ ┃ ┃ ┃   ┃ ┣ 📜EmailAuthDto.java
 ┃ ┃ ┃ ┃ ┃   ┃ ┣ 📜NicknameDto.java
 ┃ ┃ ┃ ┃ ┃   ┃ ┣ 📜SessionUserEmailUpdate.java
 ┃ ┃ ┃ ┃ ┃   ┃ ┣ 📜SessionUserNicknameUpdate.java
 ┃ ┃ ┃ ┃ ┃   ┃ ┣ 📜SignInRequest.java
 ┃ ┃ ┃ ┃ ┃   ┃ ┣ 📜SignupRequest.java
 ┃ ┃ ┃ ┃ ┃   ┃ ┣ 📜UserDto.java
 ┃ ┃ ┃ ┃ ┃   ┃ ┣ 📜UserGradeUpdateRequest.java
 ┃ ┃ ┃ ┃ ┃   ┃ ┗ 📜UserUpdateRequest.java
 ┃ ┃ ┃ ┃ ┃   ┃
 ┃ ┃ ┃ ┃ ┃   ┣ 📂filter
 ┃ ┃ ┃ ┃ ┃   ┃ ┣ 📜AuthenticationFilter.java
 ┃ ┃ ┃ ┃ ┃   ┃ ┣ 📜ExceptionHandlerFilter.java
 ┃ ┃ ┃ ┃ ┃   ┃ ┗ 📜SessionCheckFilter.java
 ┃ ┃ ┃ ┃ ┃   ┃
 ┃ ┃ ┃ ┃ ┃   ┣ 📂repository
 ┃ ┃ ┃ ┃ ┃   ┃ ┣ 📜ReadRepository.java
 ┃ ┃ ┃ ┃ ┃   ┃ ┣ 📜RoleRepository.java
 ┃ ┃ ┃ ┃ ┃   ┃ ┣ 📜SessionUserRepository.java
 ┃ ┃ ┃ ┃ ┃   ┃ ┗ 📜UserRepository.java
 ┃ ┃ ┃ ┃ ┃   ┃
 ┃ ┃ ┃ ┃ ┃   ┣ 📂service
 ┃ ┃ ┃ ┃ ┃   ┃ ┣ 📂impl
 ┃ ┃ ┃ ┃ ┃   ┃ ┃ ┣ 📜EmailServiceImpl.java
 ┃ ┃ ┃ ┃ ┃   ┃ ┃ ┣ 📜MemberServiceImpl.java
 ┃ ┃ ┃ ┃ ┃   ┃ ┃ ┣ 📜NicknameReserveServiceImpl.java
 ┃ ┃ ┃ ┃ ┃   ┃ ┃ ┣ 📜SessionUserServiceImpl.java
 ┃ ┃ ┃ ┃ ┃   ┃ ┃ ┣ 📜SignUpServiceImpl.java
 ┃ ┃ ┃ ┃ ┃   ┃ ┃ ┗ 📜UserSchedulerImpl.java
 ┃ ┃ ┃ ┃ ┃   ┃ ┃
 ┃ ┃ ┃ ┃ ┃   ┃ ┣ 📜EmailService.java
 ┃ ┃ ┃ ┃ ┃   ┃ ┣ 📜MemberService.java
 ┃ ┃ ┃ ┃ ┃   ┃ ┣ 📜NicknameReserveService.java
 ┃ ┃ ┃ ┃ ┃   ┃ ┣ 📜SessionUserService.java
 ┃ ┃ ┃ ┃ ┃   ┃ ┣ 📜SignUpService.java
 ┃ ┃ ┃ ┃ ┃   ┃ ┗ 📜UserScheduler.java
 ┃ ┃ ┃ ┃ ┃   ┃
 ┃ ┃ ┃ ┃ ┃   ┣ 📂utils
 ┃ ┃ ┃ ┃ ┃   ┃ ┣ 📜DateTimeUtil.java
 ┃ ┃ ┃ ┃ ┃   ┃ ┗ 📜FilterApiResponseUtil.java
 ┃ ┃ ┃ ┃ ┃   ┗ 📜ServerUserApplication.java
 ┃ ┃ ┃ ┃ ┃
 ┃ ┃ ┃ ┃ ┗ 📂resources
 ┃ ┃ ┃ ┃   ┣ 📜application.yml
 ┃ ┃ ┃ ┃   ┗ 📜data.sql
 ┃ ┃ ┃ ┃
 ┃ ┃ ┃ ┗ 📂test
 ┃ ┃ ┃   ┣ 📂http
 ┃ ┃ ┃   ┃ ┣ 📜Admin.http
 ┃ ┃ ┃   ┃ ┣ 📜Member.http
 ┃ ┃ ┃   ┃ ┗ 📜SignUp.http
 ┃ ┃ ┃   ┃  
 ┃ ┃ ┃   ┣ 📂java
 ┃ ┃ ┃   ┃ ┗ 📂kim.zhyun.serveruser
 ┃ ┃ ┃   ┃   ┣ 📂controller
 ┃ ┃ ┃   ┃   ┃ ┣ 📜CheckControllerTest.java
 ┃ ┃ ┃   ┃   ┃ ┣ 📜MemberControllerTest.java
 ┃ ┃ ┃   ┃   ┃ ┗ 📜SignControllerTest.java
 ┃ ┃ ┃   ┃   ┃ 
 ┃ ┃ ┃   ┃   ┣ 📂interceptor
 ┃ ┃ ┃   ┃   ┃ ┣ 📜ConnectionSessionCheckFilterTest.java
 ┃ ┃ ┃   ┃   ┃ ┗ 📜DisconnectSessionCheckFilterTest.java
 ┃ ┃ ┃   ┃   ┃ 
 ┃ ┃ ┃   ┃   ┣ 📂repository
 ┃ ┃ ┃   ┃   ┃ ┣ 📂container
 ┃ ┃ ┃   ┃   ┃ ┃ ┗ 📜RedisTestContainer.java
 ┃ ┃ ┃   ┃   ┃ ┃ 
 ┃ ┃ ┃   ┃   ┃ ┣ 📜EmailAuthStorageTest.java
 ┃ ┃ ┃   ┃   ┃ ┣ 📜NicknameStorageTest.java
 ┃ ┃ ┃   ┃   ┃ ┣ 📜PrintLog.java
 ┃ ┃ ┃   ┃   ┃ ┣ 📜RoleRepositoryTest.java
 ┃ ┃ ┃   ┃   ┃ ┗ 📜SessionUserRepositoryTest.java
 ┃ ┃ ┃   ┃   ┃ 
 ┃ ┃ ┃   ┃   ┣ 📂service
 ┃ ┃ ┃   ┃   ┃ ┗ 📂impl
 ┃ ┃ ┃   ┃   ┃   ┣ 📜MemberServiceImplTest.java
 ┃ ┃ ┃   ┃   ┃   ┗ 📜SignUpServiceImplTest.java
 ┃ ┃ ┃   ┃   ┃ 
 ┃ ┃ ┃   ┃   ┣ 📂util
 ┃ ┃ ┃   ┃   ┃ ┗ 📜TestSecurityUser.java
 ┃ ┃ ┃   ┃   ┃ 
 ┃ ┃ ┃   ┃   ┗ 📜ServerUserApplicationTest.java
 ┃ ┃ ┃   ┃   
 ┃ ┃ ┃   ┗ 📂resources
 ┃ ┃ ┃     ┣ 📜application.yml
 ┃ ┃ ┃     ┗ 📜junit-platform.properties
 ┃ ┃ ┃ 
 ┃ ┃ ┗ 📜build.gradle
 ┃ ┃
 ┃ ┃
 ┃ ┣ 📂c-server-article
 ┃ ┃ ┣ 📂build
 ┃ ┃ ┃
 ┃ ┃ ┣ 📂src
 ┃ ┃ ┃ ┣ 📂main
 ┃ ┃ ┃ ┃ ┣ 📂java
 ┃ ┃ ┃ ┃ ┃ ┗ 📂kim.zhyun.serverarticle
 ┃ ┃ ┃ ┃ ┃   ┣ 📂advice
 ┃ ┃ ┃ ┃ ┃   ┃ ┣ 📜ArticleException.java
 ┃ ┃ ┃ ┃ ┃   ┃ ┣ 📜AuthenticateException.java
 ┃ ┃ ┃ ┃ ┃   ┃ ┣ 📜GlobalAdvice.java
 ┃ ┃ ┃ ┃ ┃   ┃ ┗ 📜MemberException.java
 ┃ ┃ ┃ ┃ ┃   ┃ 
 ┃ ┃ ┃ ┃ ┃   ┣ 📂config
 ┃ ┃ ┃ ┃ ┃   ┃ ┣ 📜JpaConfig.java
 ┃ ┃ ┃ ┃ ┃   ┃ ┣ 📜RedisConfig.java
 ┃ ┃ ┃ ┃ ┃   ┃ ┗ 📜SecurityConfig.java
 ┃ ┃ ┃ ┃ ┃   ┃ 
 ┃ ┃ ┃ ┃ ┃   ┣ 📂controller
 ┃ ┃ ┃ ┃ ┃   ┃ ┗ 📜ArticleController.java
 ┃ ┃ ┃ ┃ ┃   ┃
 ┃ ┃ ┃ ┃ ┃   ┣ 📂data
 ┃ ┃ ┃ ┃ ┃   ┃ ┣ 📂entity
 ┃ ┃ ┃ ┃ ┃   ┃ ┃ ┗ 📜Article.java
 ┃ ┃ ┃ ┃ ┃   ┃ ┃
 ┃ ┃ ┃ ┃ ┃   ┃ ┣ 📂message
 ┃ ┃ ┃ ┃ ┃   ┃ ┃ ┣ 📜ExceptionMessage.java
 ┃ ┃ ┃ ┃ ┃   ┃ ┃ ┗ 📜ResponseMessage.java
 ┃ ┃ ┃ ┃ ┃   ┃ ┃
 ┃ ┃ ┃ ┃ ┃   ┃ ┣ 📂response
 ┃ ┃ ┃ ┃ ┃   ┃ ┃ ┣ 📜ApiResponse.java
 ┃ ┃ ┃ ┃ ┃   ┃ ┃ ┣ 📜ArticleResponse.java
 ┃ ┃ ┃ ┃ ┃   ┃ ┃ ┗ 📜ValidExceptionResponse.java
 ┃ ┃ ┃ ┃ ┃   ┃ ┃
 ┃ ┃ ┃ ┃ ┃   ┃ ┣ 📂type
 ┃ ┃ ┃ ┃ ┃   ┃ ┃ ┗ 📜RoleType.java
 ┃ ┃ ┃ ┃ ┃   ┃ ┃
 ┃ ┃ ┃ ┃ ┃   ┃ ┣ 📜ArticleSaveRequest.java
 ┃ ┃ ┃ ┃ ┃   ┃ ┣ 📜ArticlesDeleteRequest.java
 ┃ ┃ ┃ ┃ ┃   ┃ ┗ 📜ArticleUpdateRequest.java
 ┃ ┃ ┃ ┃ ┃   ┃
 ┃ ┃ ┃ ┃ ┃   ┣ 📂filter
 ┃ ┃ ┃ ┃ ┃   ┃ ┗ 📜ExceptionHandlerFilter.java
 ┃ ┃ ┃ ┃ ┃   ┃
 ┃ ┃ ┃ ┃ ┃   ┣ 📂respository
 ┃ ┃ ┃ ┃ ┃   ┃ ┗ 📜ArticleRepository.java
 ┃ ┃ ┃ ┃ ┃   ┃
 ┃ ┃ ┃ ┃ ┃   ┣ 📂service
 ┃ ┃ ┃ ┃ ┃   ┃ ┣ 📂impl
 ┃ ┃ ┃ ┃ ┃   ┃ ┃ ┗ 📜ArticleServiceImpl.java
 ┃ ┃ ┃ ┃ ┃   ┃ ┗ 📜ArticleService.java
 ┃ ┃ ┃ ┃ ┃   ┃
 ┃ ┃ ┃ ┃ ┃   ┣ 📂utils
 ┃ ┃ ┃ ┃ ┃   ┃ ┗ 📜FilterApiResponseUtil.java
 ┃ ┃ ┃ ┃ ┃   ┃
 ┃ ┃ ┃ ┃ ┃   ┗ 📜ServerArticleApplication.java
 ┃ ┃ ┃ ┃ ┃
 ┃ ┃ ┃ ┃ ┗ 📂resources
 ┃ ┃ ┃ ┃   ┗ 📜application.yml
 ┃ ┃ ┃ ┃
 ┃ ┃ ┃ ┗ 📂test
 ┃ ┃ ┃   ┣ 📂http
 ┃ ┃ ┃   ┃ ┗ 📜article.http
 ┃ ┃ ┃   ┃
 ┃ ┃ ┃   ┣ 📂java
 ┃ ┃ ┃   ┃ ┗ 📂kim.zhyun.serverarticle
 ┃ ┃ ┃   ┃   ┣ 📂container
 ┃ ┃ ┃   ┃   ┃ ┗ 📜RedisTestContainer.java
 ┃ ┃ ┃   ┃   ┣ 📂controller
 ┃ ┃ ┃   ┃   ┃ ┗ 📜ArticleControllerTest.java
 ┃ ┃ ┃   ┃   ┣ 📂service
 ┃ ┃ ┃   ┃   ┃ ┗ 📂impl
 ┃ ┃ ┃   ┃   ┃ ┃ ┗ 📜ArticleServiceImplTest.java
 ┃ ┃ ┃   ┃   ┣ 📂util
 ┃ ┃ ┃   ┃   ┃ ┗ 📜TestSecurityUser.java
 ┃ ┃ ┃   ┃   ┗ 📜ServerArticleApplicationTest.java
 ┃ ┃ ┃   ┃ 
 ┃ ┃ ┃   ┗ 📂resources
 ┃ ┃ ┃     ┣ 📜application.yml
 ┃ ┃ ┃     ┗ 📜junit-platform.properties
 ┃ ┃ ┃
 ┃ ┃ ┗ 📜build.gradle
 ┃ ┃ 
 ┃ ┃
 ┃ ┣ 📂gradle
 ┃ ┃
 ┃ ┣ 📜.gitignore
 ┃ ┣ 📜build.gradle
 ┃ ┗ 📜settings.gradle
 ┃
 ┗ 📜.gitignore
```