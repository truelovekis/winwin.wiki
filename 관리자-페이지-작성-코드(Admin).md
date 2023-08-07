📌**관리자 페이지**
<hr>

**기능**
* 총 4개의 페이지가 있음(회원관리, 게시판관리, 포인트 관리(사이트에서 제공), 신고관리)
* 페이지 마다 이름, 아이디, 소속 학과 또는 직무(카테고리), 날짜, 상태(멘토:멘티)를 통해 검색을 할 수 있게 검색 기능이 있음. 
* 회원 관리 페이지
- 회원 상태를 변경할 수 있음(일반회원, 영구정지)
- 게시판 상태를 변경할 수 있음(공개, 비공개)
- 신고를 받은 게시글 및 댓글 상태 변경 가능

# 💻code

## controller

<details>
<summary>AdminController</summary>

```js
@Controller
@RequiredArgsConstructor
@RequestMapping("/admin/*")
public class AdminController {

    private final AdminService adminService;

    @GetMapping("/user")
    // 전체 회원 조회
    public String adminUser(AdminVo adminVo, Model model){
        List<AdminVo> adminVoList = adminService.findTest(adminVo);
        model.addAttribute("adminVoList", adminVoList);
        return "admin/adminUser";
    }
    // 검색한 회원 조회
    @GetMapping("/result")
    public String search(AdminUserSearchVo adminUserSearchVo, Model model){
        List<AdminVo> adminVoList = adminService.findUserInfo(adminUserSearchVo);
        model.addAttribute("adminVoList", adminVoList);

        return "admin/adminUser";
    }


    // 전체 게시판 조회
    @GetMapping("/board")
    public String adminBoard(Model model){
        List<AdminVo> adminList = adminService.findBoard();
        model.addAttribute("adminList", adminList);
        return "admin/adminBoard";
    }
    // 검색한 게시판 조회
    @GetMapping("/searchBoard")
    public String adminBoardSearch(AdminBoardSearchVo adminBoardSearchVo, Model model){
        System.out.println("adminBoardSearchVo");
        System.out.println(adminBoardSearchVo);
        List<AdminVo> adminList = adminService.findSearchBoard(adminBoardSearchVo);
        model.addAttribute("adminList", adminList);
        return "admin/adminBoard";
    }


    // 전체 진로 정보 조회
    @GetMapping("/jobBoard")
    public String adminJobBoard(Model model){
        List<AdminVo> adminCareerList = adminService.findCareer();
        model.addAttribute("adminCareerList", adminCareerList);
        return "admin/adminJobBoard";
    }

    // 검색한 진로 정보 조회
    @GetMapping("/searchCareer")
    public String adminCareerSearch(AdminCareerSearchVo adminCareerSearchVo, Model model){
        List<AdminVo> adminCareerList = adminService.findSearchCareer(adminCareerSearchVo);
        model.addAttribute("adminCareerList", adminCareerList);
        return "admin/adminJobBoard";
    }

    // 전체 나눔 조회
    @GetMapping("/share")
    public String adminShare(Model model){
        List<AdminVo> adminShareList = adminService.findShare();
        model.addAttribute("adminShareList", adminShareList);

        return "admin/adminShare";
    }

    // 검색한 나눔 조회
    @GetMapping("/searchShare")
    public String adminShareSearch(AdminShareSearchVo adminShareSearchVo, Model model){
        List<AdminVo> adminShareList = adminService.findSearchShare(adminShareSearchVo);
        model.addAttribute("adminShareList", adminShareList);
        return "admin/adminShare";
    }


    // 전체 윙 조회
    @GetMapping("/point")
    public String adminPoint(AdminVo adminVo, Model model){
        List<AdminVo> adminPointList = adminService.findWing(adminVo);
        model.addAttribute("adminPointList", adminPointList);
        return "admin/adminPoint";
    }
    // 검색한 윙 조회
    @GetMapping("/searchWing")
    public String adminWingSearch(AdminWingSearchVo adminWingSearchVo, Model model){
        List<AdminVo> adminPointList = adminService.findSearchWing(adminWingSearchVo);
        model.addAttribute("adminPointList", adminPointList);
        return "admin/adminPoint";
    }


    // 전체 게시글 신고 조회
    @GetMapping("/report")
    public String adminReport(Model model, PoliceVo policeVo){
        List<PoliceVo> adminReportList = adminService.findReport(policeVo);
        model.addAttribute("adminReportList", adminReportList);
        return "admin/adminReport";
    }
    // 검색한 게시글 신고 조회
    @GetMapping("/searchReport")
    public String adminReportSearch(AdminReportSearchVo adminReportSearchVo, Model model){
        List<AdminVo> adminReportList = adminService.findSearchReport(adminReportSearchVo);
        model.addAttribute("adminReportList", adminReportList);
        return "admin/adminReport";
    }

    // 전체 댓글 신고 조회
    @GetMapping("/commentReport")
    public String adminCommentReport(Model model, PoliceCommentVo policeCommentVo){
        List<PoliceCommentVo> adminCommentReportList = adminService.findReportComment(policeCommentVo);
        model.addAttribute("adminCommentReportList", adminCommentReportList);
        return "admin/adminCommentReport";
    }

    // 검색한 댓글 신고 조회
    @GetMapping("/searchCommentReport")
    public String adminCommentReportSearch(AdminCommentReportSearchVo adminCommentReportSearchVo, Model model){
        List<AdminVo> adminCommentReportList = adminService.findSearchCommentReport(adminCommentReportSearchVo);
        model.addAttribute("adminCommentReportList", adminCommentReportList);
        return "admin/adminCommentReport";
    }

}

```
</details>
<details>
<summary>statusController</summary>

```js
@RestController
@RequiredArgsConstructor
@RequestMapping("/status/*")
public class StatusController {

    private final AdminService adminService;

    // 커뮤니티 상태 변경
    @PostMapping("/update")
    public String modifyStatus(@RequestBody Map<String, List<String>> requestBody) {
        List<String> communityNumberList = requestBody.get("communityNumber");
        List<String> communityStatusList = requestBody.get("communityStatus");

        for(int i=0; i<communityNumberList.size(); i++){
            Long communityNumber = Long.parseLong(communityNumberList.get(i));
            String communityStatus = communityStatusList.get(i);

            adminService.modifyBoardStatus(communityNumber, communityStatus);
        }


        return "변경성공";
    }

    // 진로정보 상태 변경
    @PatchMapping("/updateCareer")
    public String modifyCareer(@RequestBody Map<String, List<String>> requestBody) {
        List<String> careerInfoNumberList = requestBody.get("careerInfoNumber");
        List<String> careerInfoStatusList = requestBody.get("careerInfoStatus");

        for (int i = 0; i < careerInfoNumberList.size(); i++) {
            Long careerInfoNumber = Long.parseLong(careerInfoNumberList.get(i));
            String careerInfoStatus = careerInfoStatusList.get(i);
        adminService.modifyCareerStatus(careerInfoNumber, careerInfoStatus);
        }
        return "변경성공";
    }

    // 나눔 상태 변경
    @PatchMapping("/updateShare")
    public String modifyShare(@RequestBody Map<String, List<String>> requestBody){
        List<String> shareNumberList = requestBody.get("shareNumber");
        List<String> shareStatusList = requestBody.get("shareStatus");

        for (int i=0; i< shareNumberList.size(); i++){
            Long shareNumber = Long.parseLong(shareNumberList.get(i));
            String shareStatus = shareStatusList.get(i);
            adminService.modifyShareStatus(shareNumber, shareStatus);
        }
        return "변경성공";
    }

    // 회원 상태 변경
    @PatchMapping("/updateUser")
    public String modifyUser(@RequestBody Map<String, List<String>> requestBody) {
        List<String> userNumberList = requestBody.get("userNumber");
        List<String> userStatusList = requestBody.get("userStatus");

        for (int i = 0; i < userNumberList.size(); i++) {
            Long userNumber = Long.parseLong(userNumberList.get(i));
            String userStatus = userStatusList.get(i);
            adminService.modifyUserStatus(userNumber, userStatus);
        }
        return "변경성공";
    }

    // 신고 게시글 상태 변경
    @PatchMapping("/updateBoard")
    public void modifyBoard(@RequestBody List<PoliceVo> policeVoList){
        System.out.println(policeVoList);
        adminService.modifyBoardReportStatus(policeVoList);
//        for (int i = 0; i < policeNumberList.size(); i++) {
//            Long policeBoard = Long.parseLong(policeNumberList.get(i));
//            String boardStatus = boardStatusList.get(i);
//            adminService.modifyBoardReportStatus(policeBoard, boardStatus);
//        }
//        return "변경성공";
    }

    // 신고 댓글 상태 변경
    @PatchMapping("/updateCommentReport")
    public void modifyCommentReport2(@RequestBody List<PoliceVo> policeVoList){
        System.out.println(policeVoList);

        adminService.modifyCommentReportStatus(policeVoList);
    }


    // 직무, 학과 데이터 가져오기
    @GetMapping("/cateJob")
    public List<MainCategoryVo> findCateJob(String mainCode){

        return adminService.findCateJob();
    }

    @GetMapping("/cateDep")
    public List<MainCategoryVo> findCateDep(){
        return adminService.findCategoryH();
    }

//    @GetMapping("/list")
//    public List<AdminVo> findCategoryList(AdminVo adminVo , AdminCareerSearchVo adminCareerSearchVo){
//
//        return adminService.findSearchCareer(adminCareerSearchVo);
//    }

}

```
</details>

## service

<details>
<summary>AdminService</summary>

```js
@Service
@RequiredArgsConstructor
@Transactional
public class AdminService {
    private final AdminMapper adminMapper;


    // 전체 회원 조회
    public List<AdminVo> findTest(AdminVo adminVo) {
        return adminMapper.selectTest(adminVo);
    }

    public List<AdminVo> findUserInfo(AdminUserSearchVo adminUserSearchVo) {
        return adminMapper.getUserInfo(adminUserSearchVo);
    }

    // 전체 게시판 조회
    public List<AdminVo> findBoard() {
        return adminMapper.selectBoard();
    }

    // 검색한 게시판 조회
    public List<AdminVo> findSearchBoard(AdminBoardSearchVo adminBoardSearchVo) {
        System.out.println(adminBoardSearchVo);
        return adminMapper.selectSearchBoard(adminBoardSearchVo);
    }

    // 전체 진로 정보 조회
    public List<AdminVo> findCareer() {
        return adminMapper.selectCareer();
    }

    // 검색한 진로 정보 조회
    public List<AdminVo> findSearchCareer(AdminCareerSearchVo adminCareerSearchVo) {
        return adminMapper.selectSearchCareer(adminCareerSearchVo);
    }

    // 전체 나눔 조회
    public List<AdminVo> findShare(){
        return adminMapper.selectShare();
    }

    // 검색한 나눔 조회
    public List<AdminVo> findSearchShare(AdminShareSearchVo adminShareSearchVo){
        return adminMapper.selectSearchShare(adminShareSearchVo );
    }

    // 전체 포인트 조회
    public List<AdminVo> findWing(AdminVo adminVo) {
        return adminMapper.selectWing(adminVo);
    }

    // 검색한 포인트 조회
    public List<AdminVo> findSearchWing(AdminWingSearchVo adminWingSearchVo) {
        return adminMapper.selectSearchWing(adminWingSearchVo);
    }

    // 전체 신고 조회하기
    public List<PoliceVo> findReport(PoliceVo policeVo) {
        return adminMapper.selectReport(policeVo);
    }

    // 검색한 신고 조회하기
    public List<AdminVo> findSearchReport(AdminReportSearchVo adminReportSearchVo) {
        return adminMapper.selectSearchReport(adminReportSearchVo);
    }

    // 전체 댓글 신고 조회하기
    public List<PoliceCommentVo> findReportComment(PoliceCommentVo policeCommentVo){
        return adminMapper.selectReportComment(policeCommentVo);
    }

    // 검색한 댓글 신고 조회하기
    public List<AdminVo> findSearchCommentReport(AdminCommentReportSearchVo adminCommentReportSearchVo){
        return adminMapper.selectSearchReportComment(adminCommentReportSearchVo);
    }

    // 커뮤니티 상태 변경
    public void modifyBoardStatus(Long communityNumber, String communityStatus) {
        if (communityNumber == null || communityStatus == null) {
            throw new IllegalArgumentException("커뮤니티 수정 정보 누락");
        }

        adminMapper.updateStatus(communityNumber, communityStatus);
    }

    // 진로정보 상태 변경
    public void modifyCareerStatus(Long careerInfoNumber, String careerInfoStatus){
        if(careerInfoNumber == null || careerInfoStatus == null){
            throw new IllegalArgumentException("진로정보 수정 정보 누락");
        }
        adminMapper.updateCareer(careerInfoNumber, careerInfoStatus);
    }

    // 나눔 상태 변경
    public void modifyShareStatus(Long shareNumber, String shareStatus){
        if (shareNumber == null || shareStatus == null){
            throw new IllegalArgumentException("나눔 수정 정보 누락");
        }
        adminMapper.updateShare(shareNumber, shareStatus);
    }

    // 신고회원 상태 변경
    public void modifyUserStatus(Long userNumber, String userStatus){
        if (userNumber == null || userStatus == null ){
            throw new IllegalArgumentException("회원 수정 정보 누락");
        }
        adminMapper.updateUser(userNumber, userStatus);
    }

    // 신고 게시글 상태 변경
    public void modifyBoardReportStatus(List<PoliceVo> policeVoList) {
//        if(postNumber == null || boardStatus == null){
//            throw new IllegalArgumentException("신고 게시글 수정 정보 누락");
//        }
        String bigCode = null;
        for (int i = 0; i < policeVoList.size(); i++) {
            bigCode = policeVoList.get(i).getBigCode();
            if (bigCode.equals("400")) {
                adminMapper.updateBoard(policeVoList.get(i));
            } else if (bigCode.equals("600")) {
                adminMapper.updateReportShare(policeVoList.get(i));
            } else if (bigCode.equals("300")) {
                adminMapper.updateReportQna(policeVoList.get(i));
            } else if(bigCode.equals("500")){
                adminMapper.updateReportStudy(policeVoList.get(i));
            }
        }

    }

    // 신고 댓글 상태 변경
    public void modifyCommentReportStatus(List<PoliceVo> policeVoList){
        String bigCode = null;

        for(int i=0; i<policeVoList.size(); i++){
            bigCode = policeVoList.get(i).getBigCode();
            if(bigCode.equals("400")){
                adminMapper.updateCommunityReport(policeVoList.get(i));
            }else if(bigCode.equals("300")){
                adminMapper.updateQnaCommentReport(policeVoList.get(i));
            }
        }
    }


    // 게시글 진로정보 subCategory 정보 가져오기
    public List<MainCategoryVo> findCateJob(){
        List<MainCategoryVo> cateJob = adminMapper.getCateJob();

        return cateJob;
    }

    public List<MainCategoryVo> findCategoryH(){
        List<MainCategoryVo> categoryH = adminMapper.getCateDep();

        return categoryH;
    }

}

```
</details>

## mapper

<details>
<summary>AdminMapper.xml</summary>

```js
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE mapper PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN" "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="com.example.winwin.mapper.admin.AdminMapper">

    <!--  검색한 회원 조회  -->
    <select id="getUserInfo" parameterType="adminUserSearchVo" resultType="adminVo">
        SELECT WU.USER_NAME,
        WU.USER_NUMBER,
        WU.USER_ID,
        MC.MAIN_NAME,
        WU.USER_RRNUMBER,
        WU.USER_PHONE_NUMBER,
        M.MENTOR_STATUS,
        wu.user_position,
        WU.USER_STATUS
        FROM WW_USER WU
        LEFT OUTER JOIN MENTOR M on WU.user_number = M.USER_NUMBER
        LEFT OUTER JOIN SUB_CATEGORY SB on M.SUB_NUMBER = SB.SUB_NUMBER
        LEFT OUTER JOIN MAIN_CATEGORY MC on SB.MAIN_CODE = MC.MAIN_CODE
        <trim prefix="WHERE" prefixOverrides="AND">
            <if test="id != null and id != ''">
                AND USER_ID LIKE '%' || #{id} || '%'
            </if>
            <if test="identity != null and identity != ''">
                AND USER_IDENTITY LIKE '%' || #{identity} || '%'
            </if>
            <if test="mainCode != null and mainCode != ''">
                AND SB.MAIN_CODE LIKE '%' || #{mainCode} || '%'
            </if>
            <if test="position != null and position != ''">
                AND USER_POSITION LIKE '%' || #{position} || '%'
            </if>
        </trim>
        and user_status != 'a'
    </select>

    <!--  전체 회원 조회  -->
    <select id="selectTest" resultType="adminVo">
        SELECT WU.USER_NAME,
               WU.USER_NUMBER,
               WU.USER_ID,
               MC.MAIN_NAME,
               WU.USER_RRNUMBER,
               WU.USER_PHONE_NUMBER,
               M.MENTOR_STATUS,
               wu.user_position,
               WU.USER_STATUS
        FROM WW_USER WU
                 LEFT OUTER JOIN MENTOR M on WU.user_number = M.USER_NUMBER
                 LEFT OUTER JOIN SUB_CATEGORY SB on M.SUB_NUMBER = SB.SUB_NUMBER
                 LEFT OUTER JOIN MAIN_CATEGORY MC on SB.MAIN_CODE = MC.MAIN_CODE
        WHERE user_status != 'a'
    </select>


    <!--  전체 게시판 조회  -->
    <select id="selectBoard" resultType="adminVo">
        SELECT c.COMMUNITY_NUMBER,
               CC.CATEGORY_NAME,
               C.COMMUNITY_TITLE,
               WU.USER_NAME,
               C.COMMUNITY_DATE,
               C.COMMUNITY_STATUS
        FROM COMMUNITY C
                 LEFT OUTER JOIN COMMUNITY_CATEGORY CC ON C.category_number = CC.category_number
                 LEFT OUTER JOIN WW_USER WU on C.user_number = WU.user_number
    </select>

    <!--  검색한 게시판 조회  -->
    <select id="selectSearchBoard" resultType="adminVo" parameterType="adminBoardSearchVo">
        SELECT
        c.COMMUNITY_NUMBER,
        CC.CATEGORY_NAME,
        C.COMMUNITY_TITLE,
        WU.USER_NAME,
        C.COMMUNITY_DATE,
        C.COMMUNITY_STATUS
        FROM COMMUNITY C
        LEFT OUTER JOIN COMMUNITY_CATEGORY CC ON C.category_number = CC.category_number
        LEFT OUTER JOIN WW_USER WU on C.user_number = WU.user_number
        <trim prefix="WHERE" prefixOverrides="AND">
            <if test="name != null and name != ''">
                AND WU.USER_NAME LIKE '%' || #{name} || '%'
            </if>
            <if test="categoryCode != null and categoryCode != ''">
                AND C.CATEGORY_NUMBER LIKE '%' || #{categoryCode} || '%'
            </if>
            <if test="communityDate != null and communityDate != ''">
                AND TRUNC(C.COMMUNITY_DATE) = TO_DATE(#{communityDate}, 'YYYY-MM-DD') <!-- DB형식이 SYSDATE일 경우 -->
            </if>
            <if test="status != null and status != ''">
                AND C.COMMUNITY_STATUS LIKE '%' || #{status} || '%'
            </if>
        </trim>
    </select>


    <!-- 전체 윙 조회 -->
    <select id="selectWing" resultType="adminVo">
        SELECT WU.USER_NAME,
               WU.USER_ID,
               WU.USER_WING,
               W.WING_EARN_DATE,
               M.MENTOR_STATUS,
               wu.user_position
        FROM wing W
                 LEFT OUTER JOIN ww_user WU on WU.user_number = W.USER_NUMBER
                 LEFT OUTER JOIN MENTOR M on W.user_number = M.USER_NUMBER
        where user_status != 'a'
    </select>

    <!--  검색한 윙 조회  -->
    <select id="selectSearchWing" parameterType="adminWingSearchVo" resultType="adminVo">
        SELECT WU.USER_NAME,
        WU.USER_ID,
        WU.USER_WING,
        W.WING_EARN_DATE,
        M.MENTOR_STATUS,
        wu.user_position
        FROM wing W
        LEFT OUTER JOIN ww_user WU on WU.user_number = W.USER_NUMBER
        LEFT OUTER JOIN MENTOR M on W.user_number = M.USER_NUMBER
        <trim prefix="WHERE" prefixOverrides="AND">
            <if test="name != null and name != ''">
                AND WU.USER_NAME LIKE '%' || #{name} || '%'
            </if>
            <if test="id != null and id != ''">
                AND USER_ID LIKE '%' || #{id} || '%'
            </if>
            <if test="date != null and date != ''">
                AND TRUNC(W.WING_EARN_DATE) = TO_DATE(#{date}, 'YYYY-MM-DD') <!-- DB형식이 SYSDATE일 경우 -->
            </if>
            <if test="position != null and position != ''">
                AND wu.USER_POSITION LIKE '%' || #{position} || '%'
            </if>
        </trim>
        and user_status != 'a'
    </select>


    <!--  전제 진로 정보 조회  -->
    <select id="selectCareer" resultType="adminVo">
        SELECT c2.CAREERINFO_NUMBER,
               MC.MAIN_CODE,
               MAIN_NAME,
               CAREERINFO_TITLE,
               USER_NAME,
               CAREERINFO_DATE,
               CAREERINFO_STATUS
        FROM WW_USER WU
                 JOIN careerinfo c2 on WU.user_number = c2.user_number
                 LEFT OUTER JOIN MENTOR M on WU.user_number = M.USER_NUMBER
                 LEFT OUTER JOIN SUB_CATEGORY SB on M.SUB_NUMBER = SB.SUB_NUMBER
                 LEFT OUTER JOIN MAIN_CATEGORY MC on SB.MAIN_CODE = MC.MAIN_CODE
    </select>

    <!--  검색한 진로 정보 조회  -->
    <select id="selectSearchCareer" parameterType="adminCareerSearchVo" resultType="adminVo">
        SELECT c2.CAREERINFO_NUMBER,
        MC.MAIN_CODE,
        MAIN_NAME,
        CAREERINFO_TITLE,
        USER_NAME,
        CAREERINFO_DATE,
        CAREERINFO_STATUS
        FROM WW_USER WU
        JOIN careerinfo c2 on WU.user_number = c2.user_number
        JOIN MENTOR M on WU.user_number = M.USER_NUMBER
        JOIN SUB_CATEGORY SB on M.SUB_NUMBER = SB.SUB_NUMBER
        JOIN MAIN_CATEGORY MC on SB.MAIN_CODE = MC.MAIN_CODE
        <trim prefix="WHERE" prefixOverrides="AND">
            <if test="name != null and name != ''">
                AND WU.USER_NAME LIKE '%' || #{name} || '%'
            </if>
            <if test="mainCode != null and mainCode != ''">
                AND MC.MAIN_CODE LIKE '%' || #{mainCode} || '%'
            </if>
            <if test="date != null and date != ''">
                AND TRUNC(C2.CAREERINFO_DATE) = TO_DATE(#{date}, 'YYYY-MM-DD') <!-- DB형식이 SYSDATE일 경우 -->
            </if>
            <if test="status != null and status != ''">
                AND c2.CAREERINFO_STATUS LIKE '%' || #{status} || '%'
            </if>
        </trim>
    </select>

<!--  전체 나눔 조회  -->
    <select id="selectShare" resultType="adminVo">
    SELECT
    WU.USER_NAME,
    SHARE_NUMBER,
    SHARE_TITLE,
    SHARE_CONTENT,
    SHARE_DATE,
    share_status
    FROM WW_USER WU
    JOIN SHARE_FREE SF on WU.USER_NUMBER = SF.USER_NUMBER
    </select>

<!--  검색한 나눔 조회  -->
    <select id="selectSearchShare" parameterType="adminShareSearchVo" resultType="adminVo">
        SELECT
        WU.USER_NAME,
        SHARE_NUMBER,
        SHARE_TITLE,
        SHARE_CONTENT,
        SHARE_DATE,
        SHARE_STATUS
        FROM WW_USER wu
        JOIN SHARE_FREE SF on WU.USER_NUMBER = SF.USER_NUMBER
        <trim prefix="WHERE" prefixOverrides="AND">
            <if test="name != null and name != ''">
                AND WU.USER_NAME LIKE '%' || #{name} || '%'
            </if>
            <if test="title != null and title != ''">
                AND SF.SHARE_TITLE LIKE '%' || #{title} || '%'
            </if>
            <if test="shareDate != null and shareDate != ''">
                AND TRUNC(SF.SHARE_DATE) = TO_DATE(#{shareDate}, 'YYYY-MM-DD') <!-- DB형식이 SYSDATE일 경우 -->
            </if>
            <if test="status != null and status != ''">
                AND SF.SHARE_STATUS LIKE '%' || #{status} || '%'
            </if>
        </trim>
    </select>

    <!--  전체 게시글 신고 조회  -->
    <select id="selectReport" resultType="policeVo">
--         SELECT POLICE_NUMBER, BC.BIG_NAME, BOARD_NUMBER, PC.CATEGORY_NAME, J1. USER_NUMBER,
--                TO_CHAR(POLICE_DATE,'YYYY-MM-DD') AS POLICE_DATE,
--                TITLE, STATUS,
--                U.USER_NAME, U.USER_ID
--         FROM (
--                  SELECT POLICE_NUMBER, PB.BIG_CODE, BOARD_NUMBER, POLICE_CATEGORY, USER_NUMBER, POLICE_DATE,
--                         C.TITLE, C.STATUS
--                  FROM POLICE_BOARD PB
--                           JOIN (
--                      SELECT COMMUNITY_NUMBER, COMMUNITY_TITLE AS TITLE, COMMUNITY_STATUS AS STATUS, 400 AS BIG_CODE
--                      FROM COMMUNITY
--                  ) C
--                                ON PB.BIG_CODE = C.BIG_CODE AND PB.BOARD_NUMBER = C.COMMUNITY_NUMBER
--
--                  UNION ALL
--                  SELECT POLICE_NUMBER, PB.BIG_CODE, BOARD_NUMBER, POLICE_CATEGORY, USER_NUMBER, POLICE_DATE,
--                         Q.TITLE, Q.STATUS
--                  FROM POLICE_BOARD PB
--                           JOIN (
--                      SELECT QNA_NUMBER, QNA_TITLE AS TITLE, QNA_STATUS AS STATUS, 300 AS BIG_CODE
--                      FROM QNA
--                  ) Q
--                                ON PB.BIG_CODE = Q.BIG_CODE AND PB.BOARD_NUMBER = Q.QNA_NUMBER
--                  UNION ALL
--                  SELECT POLICE_NUMBER, PB.BIG_CODE, BOARD_NUMBER, POLICE_CATEGORY, USER_NUMBER, POLICE_DATE,
--                         CI.TITLE, CI.STATUS
--                  FROM POLICE_BOARD PB
--                           JOIN (
--                      SELECT CAREERINFO_NUMBER, CAREERINFO_TITLE AS TITLE, '0' AS STATUS, 200 AS BIG_CODE
--                      FROM CAREERINFO
--                  ) CI
--                                ON PB.BIG_CODE = CI.BIG_CODE AND PB.BOARD_NUMBER = CI.CAREERINFO_NUMBER
--                  UNION ALL
--                  SELECT POLICE_NUMBER, PB.BIG_CODE, BOARD_NUMBER, POLICE_CATEGORY, USER_NUMBER, POLICE_DATE,
--                         S.TITLE, S.STATUS
--                  FROM POLICE_BOARD PB
--                           JOIN (
--                      SELECT STUDY_NUMBER, STUDY_TITLE AS TITLE, STUDY_STATUS AS STATUS, 500 AS BIG_CODE
--                      FROM STUDY
--                  ) S
--                                ON PB.BIG_CODE = S.BIG_CODE AND PB.BOARD_NUMBER = S.STUDY_NUMBER
--                  UNION ALL
--                  SELECT POLICE_NUMBER, PB.BIG_CODE, BOARD_NUMBER, POLICE_CATEGORY, USER_NUMBER, POLICE_DATE,
--                         SH.TITLE, SH.STATUS
--                  FROM POLICE_BOARD PB
--                           JOIN (
--                      SELECT SHARE_NUMBER, SHARE_TITLE AS TITLE, SHARE_STATUS AS STATUS, 600 AS BIG_CODE
--                      FROM SHARE_FREE
--                  ) SH
--                                ON PB.BIG_CODE = SH.BIG_CODE AND PB.BOARD_NUMBER = SH.SHARE_NUMBER
--              )J1
--                  JOIN BIG_CATEGORY BC ON J1.BIG_CODE = BC.BIG_CODE
--                  JOIN POLICE_CATEGORY PC ON J1.POLICE_CATEGORY = PC.CATEGORY_NUMBER
--                  JOIN WW_USER U ON J1.USER_NUMBER = U.USER_NUMBER

        SELECT POLICE_NUMBER, BC.BIG_NAME, BC.BIG_CODE, BOARD_NUMBER, PC.CATEGORY_NAME, J1. USER_NUMBER,
        TO_CHAR(POLICE_DATE,'YYYY-MM-DD') AS POLICE_DATE,
        TITLE, STATUS, POST_NUMBER,
        U.USER_NAME, U.USER_ID
        FROM (
        SELECT POLICE_NUMBER, PB.BIG_CODE, BOARD_NUMBER, POLICE_CATEGORY, USER_NUMBER, POLICE_DATE,
        C.TITLE, C.STATUS, C.POST_NUMBER
        FROM POLICE_BOARD PB
        JOIN (
        SELECT COMMUNITY_NUMBER AS POST_NUMBER, COMMUNITY_TITLE AS TITLE, COMMUNITY_STATUS AS STATUS, 400 AS BIG_CODE
        FROM COMMUNITY
        ) C
        ON PB.BIG_CODE = C.BIG_CODE AND PB.BOARD_NUMBER = C.POST_NUMBER

        UNION ALL
        SELECT POLICE_NUMBER, PB.BIG_CODE, BOARD_NUMBER, POLICE_CATEGORY, USER_NUMBER, POLICE_DATE,
        Q.TITLE, Q.STATUS, Q.POST_NUMBER
        FROM POLICE_BOARD PB
        JOIN (
        SELECT QNA_NUMBER AS POST_NUMBER, QNA_TITLE AS TITLE, QNA_STATUS AS STATUS, 300 AS BIG_CODE
        FROM QNA
        ) Q
        ON PB.BIG_CODE = Q.BIG_CODE AND PB.BOARD_NUMBER = Q.POST_NUMBER
        UNION ALL
        SELECT POLICE_NUMBER, PB.BIG_CODE, BOARD_NUMBER, POLICE_CATEGORY, USER_NUMBER, POLICE_DATE,
        CI.TITLE, CI.STATUS, CI.POST_NUMBER
        FROM POLICE_BOARD PB
        JOIN (
        SELECT CAREERINFO_NUMBER AS POST_NUMBER, CAREERINFO_TITLE AS TITLE, '0' AS STATUS, 200 AS BIG_CODE
        FROM CAREERINFO
        ) CI
        ON PB.BIG_CODE = CI.BIG_CODE AND PB.BOARD_NUMBER = CI.POST_NUMBER
        UNION ALL
        SELECT POLICE_NUMBER, PB.BIG_CODE, BOARD_NUMBER, POLICE_CATEGORY, USER_NUMBER, POLICE_DATE,
        S.TITLE, S.STATUS, S.POST_NUMBER
        FROM POLICE_BOARD PB
        JOIN (
        SELECT STUDY_NUMBER AS POST_NUMBER, STUDY_TITLE AS TITLE, STUDY_STATUS AS STATUS, 500 AS BIG_CODE
        FROM STUDY
        ) S
        ON PB.BIG_CODE = S.BIG_CODE AND PB.BOARD_NUMBER = S.POST_NUMBER
        UNION ALL
        SELECT POLICE_NUMBER, PB.BIG_CODE, BOARD_NUMBER, POLICE_CATEGORY, USER_NUMBER, POLICE_DATE,
        SH.TITLE, SH.STATUS, SH.POST_NUMBER
        FROM POLICE_BOARD PB
        JOIN (
        SELECT SHARE_NUMBER AS POST_NUMBER, SHARE_TITLE AS TITLE, SHARE_STATUS AS STATUS, 600 AS BIG_CODE
        FROM SHARE_FREE
        ) SH
        ON PB.BIG_CODE = SH.BIG_CODE AND PB.BOARD_NUMBER = SH.POST_NUMBER
        )J1
        JOIN BIG_CATEGORY BC ON J1.BIG_CODE = BC.BIG_CODE
        JOIN POLICE_CATEGORY PC ON J1.POLICE_CATEGORY = PC.CATEGORY_NUMBER
        JOIN WW_USER U ON J1.USER_NUMBER = U.USER_NUMBER
        <trim prefix="WHERE" prefixOverrides="AND">
            <if test="userName != null and userName != ''">
                AND USER_NAME LIKE '%' || #{userName} || '%'
            </if>
            <if test="bigCode != null and bigCode != ''">
                AND J1.BIG_CODE LIKE '%' || #{bigCode} || '%'
            </if>
            <if test="categoryNumber != null and categoryNumber != ''">
                AND CATEGORY_NUMBER LIKE '%' || #{categoryNumber} || '%'
            </if>
            <if test="status != null and status != ''">
                AND STATUS LIKE '%' || #{status} || '%'
            </if>
        </trim>
        ORDER BY POLICE_DATE DESC
    </select>

    <!-- 검색한 게시글 신고 조회-->
<!--    <select id="selectSearchReport" parameterType="adminReportSearchVo" resultType="adminVo">-->
<!--        SELECT WU.USER_NUMBER,-->
<!--        pb.police_number as police_number,-->
<!--        WU.USER_NAME,-->
<!--        USER_ID,-->
<!--        big_name,-->
<!--        to_char(Pb.police_date, 'yyyy-mm-dd') as police_date,-->
<!--        PC.CATEGORY_NAME as category_name,-->
<!--        PB.BOARD_STATUS as status-->
<!--        FROM WW_USER WU-->
<!--        LEFT OUTER JOIN police_board pb on WU.user_number = pb.user_number-->
<!--        left outer join big_category bc on pb.big_code = bc.big_code-->
<!--        LEFT OUTER JOIN POLICE_CATEGORY PC ON PB.police_category = PC.category_number-->
<!--        <trim prefix="WHERE" prefixOverrides="AND">-->
<!--            <if test="name != null and name != ''">-->
<!--                AND WU.USER_NAME LIKE '%' || #{name} || '%'-->
<!--            </if>-->
<!--            <if test="bigCode != null and bigCode != ''">-->
<!--                AND bc.BIG_CODE LIKE '%' || #{bigCode} || '%'-->
<!--            </if>-->
<!--            <if test="code != null and code != ''">-->
<!--                AND PC.CATEGORY_NUMBER LIKE '%' || #{code} || '%'-->
<!--            </if>-->
<!--            <if test="status != null and status != ''">-->
<!--                AND BOARD_STATUS LIKE '%' || #{status} || '%'-->
<!--            </if>-->
<!--        </trim>-->
<!--    </select>-->

<!--  전체 댓글 신고 조회   -->
    <select id="selectReportComment" resultType="policeCommentVo">
<!--    SELECT WU.USER_NUMBER,-->
<!--           pc.police_NUMBER,-->
<!--    WU.USER_NAME,-->
<!--    USER_ID,-->
<!--    big_name,-->
<!--    Pc.comment_date,-->
<!--    PC2.CATEGORY_NAME as police_category_name,-->
<!--    pc.comment_status-->
<!--    FROM WW_USER WU-->
<!--    JOIN police_comment pc on WU.user_number = pc.user_number-->
<!--    join big_category bc on pc.big_code = bc.big_code-->
<!--    JOIN POLICE_CATEGORY PC2 on pc.police_category = PC2.category_number-->

        SELECT J1.POLICE_NUMBER, BC.BIG_NAME, COMMENT_NUMBER, PC.CATEGORY_NAME, J1. USER_NUMBER,
        TO_CHAR(COMMENT_DATE,'YYYY-MM-DD') AS COMMENT_DATE,
        CONTENT, STATUS,
        U.USER_NAME, U.USER_ID,
        BC.BIG_CODE
        FROM (
        SELECT POLICE_NUMBER, PM.BIG_CODE, CM.COMMENT_NUMBER, POLICE_CATEGORY, USER_NUMBER, COMMENT_DATE,
        CM.CONTENT, CM.STATUS
        FROM POLICE_COMMENT PM
        JOIN (
        SELECT COMMUNITY_COMMENT.COMMENT_NUMBER, COMMENT_CONTENT AS CONTENT, COMMUNITY_COMMENT_STATUS AS STATUS, 400 AS BIG_CODE
        FROM COMMUNITY_COMMENT
        ) CM
        ON PM.BIG_CODE = CM.BIG_CODE AND PM.COMMENT_NUMBER = CM.COMMENT_NUMBER

        UNION ALL
        SELECT POLICE_NUMBER, PM.BIG_CODE, QM.COMMENT_NUMBER, POLICE_CATEGORY, USER_NUMBER, COMMENT_DATE,
        QM.CONTENT, QM.STATUS
        FROM POLICE_COMMENT PM
        JOIN (
        SELECT QNA_COMMENT.COMMENT_NUMBER, COMMENT_CONTENT AS CONTENT, QNA_COMMENT_STATUS AS STATUS, 300 AS BIG_CODE
        FROM QNA_COMMENT
        ) QM
        ON PM.BIG_CODE = QM.BIG_CODE AND PM.COMMENT_NUMBER = QM.COMMENT_NUMBER
        UNION ALL
        SELECT POLICE_NUMBER, PM.BIG_CODE, SM.COMMENT_NUMBER, POLICE_CATEGORY, USER_NUMBER, COMMENT_DATE,
        SM.CONTENT, SM.STATUS
        FROM POLICE_COMMENT PM
        JOIN (
        SELECT STUDY_COMMENT.COMMENT_NUMBER, COMMENT_CONTENT AS CONTENT, STUDY_COMMENT_STATUS AS STATUS, 500 AS BIG_CODE
        FROM STUDY_COMMENT
        ) SM
        ON PM.BIG_CODE = SM.BIG_CODE AND PM.COMMENT_NUMBER = SM.COMMENT_NUMBER
        UNION ALL
        SELECT POLICE_NUMBER, PM.BIG_CODE, M.COMMENT_NUMBER, POLICE_CATEGORY, USER_NUMBER, COMMENT_DATE,
        M.CONTENT, M.STATUS
        FROM POLICE_COMMENT PM
        JOIN (
        SELECT CAREERINFO_COMMENT.COMMENT_NUMBER, COMMENT_CONTENT AS CONTENT, CAREER_COMMENT_STATUS AS STATUS, 200 AS BIG_CODE
        FROM CAREERINFO_COMMENT
        ) M
        ON PM.BIG_CODE = M.BIG_CODE AND PM.COMMENT_NUMBER = M.COMMENT_NUMBER

        )J1
        JOIN BIG_CATEGORY BC ON J1.BIG_CODE = BC.BIG_CODE
        JOIN POLICE_CATEGORY PC ON J1.POLICE_CATEGORY = PC.CATEGORY_NUMBER
        JOIN WW_USER U ON J1.USER_NUMBER = U.USER_NUMBER
        <trim prefix="WHERE" prefixOverrides="AND">
            <if test="userName != null and userName != ''">
                AND U.USER_NAME LIKE '%' || #{userName} || '%'
            </if>
            <if test="bigCode != null and bigCode != ''">
                AND bc.BIG_CODE LIKE '%' || #{bigCode} || '%'
            </if>
            <if test="categoryNumber != null and categoryNumber != ''">
                AND PC.CATEGORY_NUMBER LIKE '%' || #{categoryNumber} || '%'
            </if>
            <if test="status != null and status != ''">
                AND STATUS LIKE '%' || #{status} || '%'
            </if>
        </trim>
    </select>
<!--  검색한 댓글 신고 조회  -->
<!--    <select id="selectSearchReportComment" parameterType="adminCommentReportSearchVo" resultType="adminVo">-->
<!--        SELECT WU.USER_NUMBER,-->
<!--               pc.police_number,-->
<!--               WU.USER_NAME,-->
<!--               USER_ID,-->
<!--               big_name,-->
<!--               Pc.comment_date,-->
<!--               PC2.CATEGORY_NAME as police_category_name,-->
<!--               pc.comment_status-->
<!--        FROM WW_USER WU-->
<!--                 LEFT OUTER JOIN police_comment pc on WU.user_number = pc.user_number-->
<!--                 left outer join big_category bc on pc.big_code = bc.big_code-->
<!--                 LEFT OUTER JOIN POLICE_CATEGORY PC2 on pc.police_category = PC2.category_number-->
<!--        <trim prefix="WHERE" prefixOverrides="AND">-->
<!--            <if test="name != null and name != ''">-->
<!--                AND WU.USER_NAME LIKE '%' || #{name} || '%'-->
<!--            </if>-->
<!--            <if test="bigCode != null and bigCode != ''">-->
<!--                AND bc.BIG_CODE LIKE '%' || #{bigCode} || '%'-->
<!--            </if>-->
<!--            <if test="code != null and code != ''">-->
<!--                AND PC2.CATEGORY_NUMBER LIKE '%' || #{code} || '%'-->
<!--            </if>-->
<!--            <if test="status != null and status != ''">-->
<!--                AND COMMENT_STATUS LIKE '%' || #{status} || '%'-->
<!--            </if>-->
<!--        </trim>-->
<!--    </select>-->


    <!--  게시판(커뮤니티) 상태 변경  -->
    <update id="updateStatus">
        update COMMUNITY
        set COMMUNITY_STATUS = #{communityStatus}
        where COMMUNITY_NUMBER = #{communityNumber}
    </update>

    <!--  게시판(진로정보) 상태 변경  -->
    <update id="updateCareer">
        update CAREERINFO
        set CAREERINFO_STATUS = #{careerInfoStatus}
        where CAREERINFO_NUMBER = #{careerInfoNumber}
    </update>

<!--  게시판(나눔) 상태 변경  -->
    <update id="updateShare">
        update SHARE_FREE
        set SHARE_STATUS = #{shareStatus}
        where SHARE_NUMBER = #{shareNumber}
    </update>

<!--  회원 상태 변경  -->
        <update id="updateUser">
            update WW_USER
            set USER_STATUS = #{userStatus}
            where USER_NUMBER = #{userNumber}
        </update>


<!-- 신고 게시글(커뮤니티) 상태 변경 -->
    <update id="updateBoard">
    update community
    set community_status = #{status}
    where community_number = #{postNumber}
    </update>

<!--  신고 게시글 (나눔) 상태 변경  -->
<update id="updateReportShare">
    update share_free
    set share_status = #{status}
    where share_number = #{postNumber}
</update>

    <!--  신고 게시글 (Qna) 상태 변경  -->
    <update id="updateReportQna">
        update qna
        set qna_status = #{status}
        where qna_number = #{postNumber}
    </update>

    <!--  신고 게시글 (모임) 상태 변경  -->
    <update id="updateReportStudy">
        update study
        set study_status = #{status}
        where study_number = #{postNumber}
    </update>

<!-- 신고 댓글(커뮤니티) 상태 변경  -->
         <update id="updateCommunityReport">
             update community_comment
            set community_comment_status = #{status}
            where comment_number = #{commentNumber}
         </update>

<!--  신고 댓글(QnA) 상태 변경  -->
    <update id="updateQnaCommentReport">
        update qna_comment
        set qna_comment_status = #{status}
        where comment_number = #{commentNumber}
    </update>


<!--  게시글 신고 상태 변경  -->

    <!-- 게시글 진로정보 mainCategory 정보 가져오기 -->
    <select id="getCateDep" resultType="mainCategoryVo">
        SELECT *
        FROM MAIN_CATEGORY mc
        WHERE MAIN_CODE LIKE '1__'
    </select>

    <select id="getCateJob" resultType="mainCategoryVo">
        SELECT *
        FROM MAIN_CATEGORY mc
        WHERE MAIN_CODE LIKE '2__'
    </select>

</mapper>


```
</details>

## js

<details>
<summary>adminBoard.js</summary>

```js
$(document).ready(function () {
    $("input.check").change(function () {
        var checkboxes = $("input.check:checked");
        var checkboxIndexes = checkboxes
            .map(function () {
                return $(this).closest("tr").index();
            })
            .get();

        checkboxes.each(function () {
            var checkbox = $(this);
            var checkboxIndex = checkbox.closest("tr").index();
            var isChecked = checkbox.is(":checked");

            if (isChecked) {
                $(".user-table tbody tr:eq(" + checkboxIndex + ") .public-secret-select").change(function () {
                    var selectElement = $(this);
                    var selectValue = selectElement.val();
                    handlePublicSecret(checkboxIndexes, selectValue);
                });
            }
        });
    });
});

function handlePublicSecret(checkboxIndexes, selectValue) {
    checkboxIndexes.forEach(function (index) {
        var publicSecretButton = $(".user-table tbody tr:eq(" + index + ") .public-secret-button");

        if (selectValue === "1") {
            publicSecretButton.text("공개").css({
                "background-color": "#eaf4ff",
                color: "#007aff",
            });
        } else if (selectValue === "0") {
            publicSecretButton.text("비공개").css({
                "background-color": "rgb(255, 237, 237)",
                color: "red",
            });
        }
    });
}
```

</details>

<details>
<summary>adminJobBoard.js</summary>

```js
import * as admin from './module/adminModule.js';

// mainCategory 불러오기
// 1차 카테고리
let $category1 = $(".search-text2");
// 2차 카테고리
// let $jobBox = $(".second-job-box");
// // 3차 카테고리
// let $depBox = $(".third-job-box");

$(".maincode").on("change", function () {
    let $jobList = $(".job-list");
    let $depList = $('.dep-list');
    let value = $(this).val();

    $jobList.hide();
    $depList.hide();

    console.log(value);

    if(value == "1"){
        $jobList.show();
        $jobList.css('opacity', '1');
        admin.careerJobList(makeJobList);
    }else if(value == '2'){
        $depList.show();
        $depList.css('opacity', '1');
        admin.careerDepList(makeDepList);
    }
    // if($(this).val() == "2"){
    //     $.ajax({
    //         url: "/status/CateDep",
    //         type: "get",
    //         data: {mainCode: ss},
    //         dataType : 'json',
    //         success: function (result) {
    //             makeMiddleCate(result);
    //         },
    //     });
    // }
    // $('.job-list').html(text);
});

$('.list1').on('click', '.code-btn', function (){
    console.log($(this).data('code'));
    $('#main-code').val($(this).data('code'));
});

// 2, 3차 카테고리 선택 시 항목 띄어주는 함수

function makeDepList(result){
    let text = '';

    result.forEach(obj => {
        text += `
            <li class="dep-big-cateogry">
                <input type="checkbox" name="dep-checked01" class="dep-chk" id="dep-checked01"
                       style="font-family: NanumSquareAcr;">
                <label for="dep-checked01" style="cursor: pointer;" >
                    <span class="dep-name">
                      <span data-code="${obj.mainCode}" class="code-btn">${obj.mainName}</span>
                    </span> 
                </label>
            </li>
        `;
    })
    $('.dep-category').html(text);
    clickOption2();
}

function makeJobList(result){
    let text2 = '';

    result.forEach(r => {
        text2 += `
            <li class="job-big-cateogry">
            <input type="checkbox" name="job-checked01" class="job-chk" id="job-checked01" style="font-family: NanumSquareAcr;">
                <label for="job-checked01" style="cursor: pointer;" >
                    <span class="job-name">
                      <span data-code="${r.mainCode}" class="code-btn">${r.mainName}</span>
                    </span>
                </label>
            </li>
        `;
    });
    $('.job-category').html(text2);
    clickOption();

    return text2;
}

// 직무 or 학과 checkbox클릭시 발생되는 이벤트

// $("#job-dep").on("change", function () {
//     console.log($(this).val());
//     let val = $(this).val();
//     let $jobList = $(".job-list");
//     let $depList = $(".dep-list");
//
//     if (val == "") {
//         $jobList.hide();
//         $depList.hide();
//     } else if (val == "1") {
//         $jobList.show();
//         $depList.hide();
//     } else if (val == "2") {
//         $jobList.hide();
//         $depList.show();
//     }
// });


// 직무 or 학과 선택 시 check박스 background-color 변경
let $jobSelect = $(".job-big-cateogry");
let $depSelect = $(".dep-big-cateogry");
let $selectedCheckbox = null;

function clickOption() {
    let $jobSelect = $(".job-big-cateogry");
    $('.job-name').on("click", $('.code-btn') ,function () {
        if ($selectedCheckbox != null) {
            $selectedCheckbox.css("background-color", "");
            $selectedCheckbox.css("color", "");
            $selectedCheckbox.css("font-weight", "");
        }

        $selectedCheckbox = $(this); // 새로 선택한 체크박스 저장

        $selectedCheckbox.css("background-color", "#eaf4ff");
        $selectedCheckbox.css("padding" , "10px 5PX");
        $selectedCheckbox.css("border-radius", "5px");
        $selectedCheckbox.css("color", "#007aff");
        $selectedCheckbox.css("font-weight", "bold");
    });
}


function clickOption2 (){
    let $depSelect = $(".dep-big-cateogry");
    $('.dep-name').on("click", $('.dep-big-category'), function () {
        if ($selectedCheckbox != null) {
            $selectedCheckbox.css("background-color", "");
            $selectedCheckbox.css("color", "");
            $selectedCheckbox.css("font-weight", "");
        }

        $selectedCheckbox = $(this); // 새로 선택한 체크박스 저장
        // $selectedCheckbox.css("background-color", "#eaf4ff");
        $selectedCheckbox.css("background-color", "#eaf4ff");
        $selectedCheckbox.css("padding" , "10px 5PX");
        $selectedCheckbox.css("border-radius", "5px");
        $selectedCheckbox.css("color", "#007aff");
        $selectedCheckbox.css("font-weight", "bold");
    });
}

// $depSelect.on("click", function () {
//     if ($selectedCheckbox !== null) {
//         $selectedCheckbox.css("background-color", "");
//         $selectedCheckbox.css("color", "");
//         $selectedCheckbox.css("font-weight", "");
//     }
//
//     $selectedCheckbox = $(this); // 새로 선택한 체크박스 저장
//     $selectedCheckbox.css("background-color", "#eaf4ff");
//     $selectedCheckbox.css("color", "#007aff");
//     $selectedCheckbox.css("font-weight", "bold");
// });

// 체크박스 선택하고 공개 비공개 설정하기
$(document).ready(function () {
    $("input.check").change(function () {
        var checkboxes = $("input.check:checked");
        var checkboxIndexes = checkboxes
            .map(function () {
                return $(this).closest("tr").index();
            })
            .get();

        checkboxes.each(function () {
            var checkbox = $(this);
            var checkboxIndex = checkbox.closest("tr").index();
            var isChecked = checkbox.is(":checked");

            if (isChecked) {
                $(".user-table tbody tr:eq(" + checkboxIndex + ") .public-secret-select").change(function () {
                    var selectElement = $(this);
                    var selectValue = selectElement.val();
                    handlePublicSecret(checkboxIndexes, selectValue);
                });
            }
        });
    });
});

function handlePublicSecret(checkboxIndexes, selectValue) {
    checkboxIndexes.forEach(function (index) {
        var publicSecretButton = $(".user-table tbody tr:eq(" + index + ") .public-secret-button");

        if (selectValue === "1") {
            publicSecretButton.text("공개").css({
                "background-color": "#eaf4ff",
                color: "#007aff",
            });
        } else if (selectValue === "0") {
            publicSecretButton.text("비공개").css({
                "background-color": "rgb(255, 237, 237)",
                color: "red",
            });
        }
    });
}

// span에 디비 값 넣기


// 검색 눌렀을 때
// $('.search-btn').on('click', function (){
//     let codeNumber = $('.codeNumber').data('codenum');
//     let userNumber = $(this).closest('.admin-category').find('.board-category').data('code');
//     // console.log(userNumber);
//
//     let listNumber = $(this).closest('.list-name').find('.code-btn').val();
//     let listCode = $(this).find('.code-btn').val();
//     console.log(listCode);
//     console.log(listNumber);
//
//     let code = $(this).closest('.job-list').find('.code-btn').val();
//
//     // console.log(code);
//
//     $.ajax({
//         url : '/status/list',
//         data : {mainCode : code},
//         type : 'get',
//         success : function (result){
//             list(result);
//         },
//         error : function (){
//             console.log("실패했다 이녀석아")
//         }
//     });
//
// });
//
// function list(result){
//     let text = '';
//
//     result.forEach(r => {
//         text += `
//         <tr class="user-table-category">
//                         <td class="checkbox">
//                             <input type="checkbox" name="" class="check check-box" id="checking"
//                                    th:data-number="${r.careerInfoNumber}">
//                         </td>
//                         <input type="hidden" data-codenum="${r.mainCode}" class="codeNumber">
//                         <td class="board-category" data-value="${r.mainCode}" align="center">${r.mainName}</td>
//                         <td class="board-name" align="center">${r.careerInfoTitle}</td>
//                         <td class="board-writer" align="center">${r.userName}</td>
//                         <td class="board-writer-date" align="center">${r.careerInfoDate}</td>
//                         <td class="board-public-secret" align="center">
//                             <select name="public-secret-select" class="public-secret-select" style="font-family: NanumSquareAcr;">
//                                 <option value="">선택</option>
//                                 <option value="1">공개</option>
//                                 <option value="0">비공개</option>
//                             </select>
//                         </td>
//                         <td className="board-status" align="center">`;
//                         if(r.careerInfoStatus == 1){
//                             text += `
//                             <div class="public-button public-secret-button Y">공개</div>
//                             `;
//                         }
//
//                         if(r.careerInfoStatus == 0){
//                             text += `
//                             <div class="public-button public-secret-button N">비공개</div>
//                             `;
//                         }
//                     text += `
//                     </td>
//                     </tr>`;
//
//     });
//     $('tbody').html(text);
// }
```

</details>

<details>
<summary>adminReport.js</summary>

```js
$(document).ready(function () {
    $("input.check").change(function () {
        var checkbox = $(this);
        var isChecked = checkbox.is(":checked");
        var row = checkbox.closest("tr");

        if (isChecked) {
            var selectElement = row.find(".user-report-select");
            var selectValue = selectElement.val();
            handleReportSelect(row, selectValue);
        } else {
            resetReportSelect(row);
        }
    });

    $(".user-report-select").change(function () {
        var selectElement = $(this);
        var row = selectElement.closest("tr");
        var isChecked = row.find("input.check").is(":checked");

        if (isChecked) {
            var selectValue = selectElement.val();
            handleReportSelect(row, selectValue);
        }
    });

    function handleReportSelect(row, selectValue) {
        var blindButton = row.find(".blind-button");
        var successButton = row.find(".success-button");

        if (selectValue === "2") {
            blindButton.text("신고회원").css({
                "background-color": "rgb(255 214 156 / 57%)",
            color: "rgb(254, 143, 0)",
            });
            successButton.text("신고회원").css({
                "background-color": "rgb(255 214 156 / 57%)",
                color: "rgb(254, 143, 0)",
            });
        // } else if (selectValue === "2") {
        //     blindButton.text("14일 정지").css({
        //         "background-color": "#eaf4ff",
        //         color: "#007aff",
        //     });
        //     successButton.text("14일 정지").css({
        //         "background-color": "#eaf4ff",
        //         color: "#007aff",
        //     });
        } else if (selectValue === "1") {
            blindButton.text("일반회원").css({
                "background-color": "#eaf4ff",
                color: "#007aff",
            });
            successButton.text("30일 정지").css({
                "background-color": "#eaf4ff",
                color: "#007aff",
            });
        } else if (selectValue === "3") {
            blindButton.text("영구 정지").css({
                "background-color": "rgb(255, 237, 237)",
                color: "red",
            });
            successButton.text("영구 정지").css({
                "background-color": "rgb(255, 237, 237)",
                color: "red",
            });
        }
    }

    function resetReportSelect(row) {
        // var blindButton = row.find(".blind-button");
        var successButton = row.find(".success-button");

        // blindButton.text("신고회원").css({
        //     "background-color": "#eaf4ff",
        //     color: "#007aff",
        // });
        successButton.text("영구 정지").css({
            "background-color": "rgb(220 255 226)",
            color: "#587c60",
        });
    }
});

```

</details>

<details>
<summary>adminUser.js</summary>

```js
// 프로필 이미지 변경
let $fileInput = $("#adminImageUpload");

$fileInput.on("change", function () {
    let src = URL.createObjectURL(this.files[0]);
    $(".pfp-icon-image").attr("src", src);
    console.log(src);
});

//체크박스 전체선택

$("#checkAll").on("click", function () {
    console.log("checkAll");
    if ($(this).is(":checked")) {
        $(".check").prop("checked", true);
    } else {
        $(".check").prop("checked", false);
    }
});

$(".check").on("click", function () {
    console.log("check");
    if ($(".check:checked").length === $(".check").length) {
        $("#checkAll").prop("checked", true);
    } else {
        $("#checkAll").prop("checked", false);
    }
});

// let $OfficeWorkersBtn = $('.officeWorkers');
// let $CollegeStudentBtn = $('.collegeStudent');
//
// $OfficeWorkersBtn.on('change', function(){
//     $(this).parents('.select-btn').find('.hideNone').show();
//     $(this).parents('.select-btn').find('.hide').hide();
// });
//
// $CollegeStudentBtn.on('change', function(){
//     $(this).parents('.select-btn').find('.hideNone').hide();
//     $(this).parents('.select-btn').find('.hide').show();
// });

$("#identity").on("change", function () {
    console.log($(this).val());
    let val = $(this).val();
    let $first = $(".hideNone");
    let $second = $(".hide");
    let $third = $(".hide2")

    if (val == 'W') {
        $first.show();
        $second.hide();
        $third.hide();
    } else if (val == 'U') {
        $first.hide();
        $second.show();
        $third.hide();
    } else if (val == 'H') {
        $first.hide();
        $second.hide();
        $third.show();
    }
});

```

</details>

<details>
<summary>careerStatus.js</summary>

```js
// 진로정보 상태 변경
$(document).ready(function() {
    $("#changeStatusBtn").on("click", function() {
        changeStatus();
    });
});


function changeStatus() {
    let $checkedBox = $('.check-box:checked');
    let careerInfoNumber = [];
    let careerInfoStatus = [];

    for(let i=0; i<$checkedBox.length; i++){
        careerInfoNumber.push( $checkedBox.eq(i).data('number'));
        careerInfoStatus.push($checkedBox.closest('.user-table-category').find('.public-secret-select').val());
    }


    console.log(careerInfoNumber)
    console.log('=============================')
    console.log(careerInfoStatus)
    // var communityNumber = document.getElementById("communityNumber").value;
    // var currentStatus = document.getElementById("currentStatus").value; // 현재 상태 값을 가져옵니다.

    if (careerInfoNumber === "") {
        alert("게시글 번호를 입력해주세요.");
        return false;
    }

    // var newStatus = currentStatus == "1" ? "0" : "1";

    $.ajax({
        type: "PATCH",
        url: "/status/updateCareer",
        contentType: "application/json; charset=utf-8",
        traditional : true,
        data: JSON.stringify({careerInfoNumber: careerInfoNumber, careerInfoStatus: careerInfoStatus}),
        success: function() {
            alert("변경 성공");
        },
        error: function() {
            alert("변경 실패");
        }
    });
}
```

</details>

<details>
<summary>commentReportStatus.js</summary>

```js
// 댓글신고 상태 변경
$(document).ready(function() {
    $("#changeStatusBtn").on("click", function() {
        changeStatus2();
    });
});

function changeStatus2() {
    let $checkedBox = $('.check-box:checked');
    let policeVo = {};
    let policeVoArr = [];

    let commentNumber = [];
    let status = [];
    let bigCode = [];

    for(let i=0; i<$checkedBox.length; i++){
        policeVo.commentNumber= $checkedBox.eq(i).data('number');
        policeVo.status = $checkedBox.eq(i).closest('.user-table-category').find('.user-report-select').val();
        policeVo.bigCode = $checkedBox.eq(i).data('code');

        policeVoArr.push({...policeVo});
    }

    console.log(policeVoArr)


    // console.log(commentNumber)
    // console.log('=============================')
    // console.log(status)
    // var communityNumber = document.getElementById("communityNumber").value;
    // var currentStatus = document.getElementById("currentStatus").value; // 현재 상태 값을 가져옵니다.

    // if (commentNumber == "") {
    //     alert("게시글 번호를 입력해주세요.");
    //     return false;
    // }

    // var newStatus = currentStatus == "1" ? "0" : "1";
    // let status = $('.status1').val() == '1' ? '0' : '1';
    // let commentNumber1 = $('.commentNumber1').val();
    // console.log(commentNumber);
    $.ajax({
        type: "PATCH",
        url: "/status/updateCommentReport",
        contentType: "application/json; charset=utf-8",
        data: JSON.stringify(policeVoArr),
        success: function() {
            // console.log(commentNumber);
            // alert("변경 성공");
            // $('.status1').val(status);
            // console.log(status);
        },
        error: function() {
            alert("변경 실패");
        }
    });
}




// $('#changeStatusBtn').on('click', function (){
//     let status = $('.status1').val() == '1' ? '0' : '1';
//     let commentNumber1 = $('.commentNumber1').val();
//     let code = $('#checking').data('code');
//     console.log("--------------------")
//     console.log(commentNumber1);
//     console.log("--------------------")
//     $.ajax({
//         type: "PATCH",
//         url: "/status/updateCommentReport",
//         contentType: "application/json; charset=utf-8",
//         traditional : true,
//         data: JSON.stringify({commentNumber: commentNumber1, status: status, bigCode : code}),
//         success: function() {
//             console.log(commentNumber1);
//             alert("변경 성공");
//             $('.status1').val(status);
//             console.log(status);
//         },
//         error: function() {
//             alert("변경 실패");
//         }
//     });
// })


// 체크박스 선택시 색깔 변경
$(document).ready(function () {
    $("input.check").change(function () {
        var checkbox = $(this);
        var isChecked = checkbox.is(":checked");
        var row = checkbox.closest("tr");

        if (isChecked) {
            var selectElement = row.find(".user-report-select");
            var selectValue = selectElement.val();
            handleReportSelect(row, selectValue);
        } else {
            resetReportSelect(row);
        }
    });

    $(".user-report-select").change(function () {
        var selectElement = $(this);
        var row = selectElement.closest("tr");
        var isChecked = row.find("input.check").is(":checked");

        if (isChecked) {
            var selectValue = selectElement.val();
            handleReportSelect(row, selectValue);
        }
    });

    function handleReportSelect(row, selectValue) {
        var blindButton = row.find(".blind-button");
        var successButton = row.find(".success-button");

        if (selectValue === "1") {
            blindButton.text("공개").css({
                "background-color": "#eaf4ff",
                color: "#007aff",
            });
            successButton.text("공개").css({
                "background-color": "#eaf4ff",
                color: "#007aff",
            });
            // } else if (selectValue === "2") {
            //     blindButton.text("14일 정지").css({
            //         "background-color": "#eaf4ff",
            //         color: "#007aff",
            //     });
            //     successButton.text("14일 정지").css({
            //         "background-color": "#eaf4ff",
            //         color: "#007aff",
            //     });
            // } else if (selectValue === "3") {
            //     blindButton.text("30일 정지").css({
            //         "background-color": "#eaf4ff",
            //         color: "#007aff",
            //     });
            //     successButton.text("30일 정지").css({
            //         "background-color": "#eaf4ff",
            //         color: "#007aff",
            //     });
        } else if (selectValue === "0") {
            blindButton.text("비공개").css({
                "background-color": "rgb(255, 237, 237)",
                color: "red",
            });
            successButton.text("비공개").css({
                "background-color": "rgb(255, 237, 237)",
                color: "red",
            });
        }
    }

    function resetReportSelect(row) {
        // var blindButton = row.find(".blind-button");
        var successButton = row.find(".success-button");

        // blindButton.text("신고회원").css({
        //     "background-color": "#eaf4ff",
        //     color: "#007aff",
        // });
        successButton.text("영구 정지").css({
            "background-color": "rgb(220 255 226)",
            color: "#587c60",
        });
    }
});

```

</details>

<details>
<summary>reportStatus.js</summary>

```js
// 신고게시글 상태 변경
$(document).ready(function() {
    $("#changeStatusBtn").on("click", function() {
        changeStatus3();
    });
});


function changeStatus3() {
    let $checkedBox = $('.check-box:checked');
    let policeVo = {};
    let policeVoArr = [];

    let postNumber = [];
    let status = [];
    let bigCode = [];

    for(let i=0; i<$checkedBox.length; i++){
        policeVo.postNumber= $checkedBox.eq(i).data('number');
        policeVo.status = $checkedBox.eq(i).closest('.user-table-category').find('.user-report-select').val();
        policeVo.bigCode = $checkedBox.eq(i).data('code');

        policeVoArr.push({...policeVo});
    }


    console.log(policeVoArr)
    // var communityNumber = document.getElementById("communityNumber").value;
    // var currentStatus = document.getElementById("currentStatus").value; // 현재 상태 값을 가져옵니다.

    // if (policeNumber == "") {
    //     alert("게시글 번호를 입력해주세요.");
    //     return false;
    // }

    // var newStatus = currentStatus == "1" ? "0" : "1";

    $.ajax({
        type: "patch",
        url: "/status/updateBoard",
        contentType: "application/json; charset=utf-8",
        traditional : true,
        data: JSON.stringify(policeVoArr),
        success: function() {
            alert("변경 성공");
        },
        error: function() {
            alert("변경 실패");
        }
    });
}

$(document).ready(function () {
    $("input.check").change(function () {
        var checkbox = $(this);
        var isChecked = checkbox.is(":checked");
        var row = checkbox.closest("tr");

        if (isChecked) {
            var selectElement = row.find(".user-report-select");
            var selectValue = selectElement.val();
            handleReportSelect(row, selectValue);
        } else {
            resetReportSelect(row);
        }
    });

    $(".user-report-select").change(function () {
        var selectElement = $(this);
        var row = selectElement.closest("tr");
        var isChecked = row.find("input.check").is(":checked");

        if (isChecked) {
            var selectValue = selectElement.val();
            handleReportSelect(row, selectValue);
        }
    });

    function handleReportSelect(row, selectValue) {
        var blindButton = row.find(".blind-button");
        var successButton = row.find(".success-button");

        if (selectValue === "1") {
            blindButton.text("공개").css({
                "background-color": "rgb(255, 214 ,156)",
                color: "rgb(254, 143, 0)",
            });
            successButton.text("공개").css({
                "background-color": "rgb(255, 214 ,156)",
                color: "rgb(254, 143, 0)",
            });

        } else if (selectValue === "0") {
            blindButton.text("비공개").css({
                "background-color": "rgb(255, 237, 237)",
                color: "red",
            });
            successButton.text("비공개").css({
                "background-color": "rgb(255, 237, 237)",
                color: "red",
            });
        }
    }
});

```

</details>

<details>
<summary>shareStatus.js</summary>

```js
// 나눔 상태 변경
$(document).ready(function() {
    $("#changeStatusBtn").on("click", function() {
        changeStatus();
    });
});


function changeStatus() {
    let $checkedBox = $('.check-box:checked');
    let shareNumber = [];
    let shareStatus = [];

    for(let i=0; i<$checkedBox.length; i++){
        shareNumber.push( $checkedBox.eq(i).data('number'));
        shareStatus.push($checkedBox.closest('.user-table-category').find('.public-secret-select').val());
    }


    console.log(shareNumber)
    console.log('=============================')
    console.log(shareStatus)
    // var communityNumber = document.getElementById("communityNumber").value;
    // var currentStatus = document.getElementById("currentStatus").value; // 현재 상태 값을 가져옵니다.

    if (shareNumber === "") {
        alert("게시글 번호를 입력해주세요.");
        return false;
    }

    // var newStatus = currentStatus == "1" ? "0" : "1";

    $.ajax({
        type: "PATCH",
        url: "/status/updateShare",
        contentType: "application/json; charset=utf-8",
        traditional : true,
        data: JSON.stringify({shareNumber: shareNumber, shareStatus: shareStatus}),
        success: function() {
            alert("변경 성공");
        },
        error: function() {
            alert("변경 실패");
        }
    });
}


// 선택시 비공개로 바꾸기
$(document).ready(function () {
    $("input.check").change(function () {
        var checkboxes = $("input.check:checked");
        var checkboxIndexes = checkboxes
            .map(function () {
                return $(this).closest("tr").index();
            })
            .get();

        checkboxes.each(function () {
            var checkbox = $(this);
            var checkboxIndex = checkbox.closest("tr").index();
            var isChecked = checkbox.is(":checked");

            if (isChecked) {
                $(".user-table tbody tr:eq(" + checkboxIndex + ") .public-secret-select").change(function () {
                    var selectElement = $(this);
                    var selectValue = selectElement.val();
                    handlePublicSecret(checkboxIndexes, selectValue);
                });
            }
        });
    });
});

function handlePublicSecret(checkboxIndexes, selectValue) {
    checkboxIndexes.forEach(function (index) {
        var publicSecretButton = $(".user-table tbody tr:eq(" + index + ") .public-secret-button");

        if (selectValue === "1") {
            publicSecretButton.text("공개").css({
                "background-color": "#eaf4ff",
                color: "#007aff",
            });
        } else if (selectValue === "2") {
            publicSecretButton.text("비공개").css({
                "background-color": "rgb(255, 237, 237)",
                color: "red",
            });
        }
    });
}
```

</details>

<details>
<summary>status.js</summary>

```js
// 커뮤니티 상태 변경
$(document).ready(function() {
    $("#changeStatusBtn").on("click", function() {
        changeStatus();
    });
});

// <button id="changeStatusBtn">변경</button>

function changeStatus() {
    let $checkedBox = $('.check-box:checked');
    let communityNumber = [];
    let currentStatus = [];

    for(let i=0; i<$checkedBox.length; i++){
        communityNumber.push( $checkedBox.eq(i).data('number'));
        currentStatus.push($checkedBox.closest('.user-table-category').find('.public-secret-select').val());
    }


    console.log(communityNumber)
    console.log('=============================')
    console.log(currentStatus)
    // var communityNumber = document.getElementById("communityNumber").value;
    // var currentStatus = document.getElementById("currentStatus").value; // 현재 상태 값을 가져옵니다.

    if (communityNumber === "") {
        alert("게시글 번호를 입력해주세요.");
        return false;
    }

    // var newStatus = currentStatus == "1" ? "0" : "1";

    $.ajax({
        type: "POST",
        url: "/status/update",
        contentType: "application/json; charset=utf-8",
        traditional : true,
        data: JSON.stringify({communityNumber: communityNumber, communityStatus: currentStatus}),
        success: function() {
            alert("변경이 완료되었습니다.");
        },
        error: function() {
            alert("변경에 실패하였습니다.");
        }
    });
}





```

</details>

<details>
<summary>userStatus.js</summary>

```js
// 신고회원 상태 변경
$(document).ready(function() {
    $("#changeStatusBtn").on("click", function() {
        changeStatus();
    });
});


function changeStatus() {
    let $checkedBox = $('.check-box:checked');
    let userNumber = [];
    let userStatus = [];

    for(let i=0; i<$checkedBox.length; i++){
        userNumber.push( $checkedBox.eq(i).data('number'));
        userStatus.push($checkedBox.closest('.user-table-category').find('.user-report-select').val());
    }


    console.log(userNumber)
    console.log('=============================')
    console.log(userStatus)
    // var communityNumber = document.getElementById("communityNumber").value;
    // var currentStatus = document.getElementById("currentStatus").value; // 현재 상태 값을 가져옵니다.

    if (userNumber === "") {
        alert("게시글 번호를 입력해주세요.");
        return false;
    }

    // var newStatus = currentStatus == "1" ? "0" : "1";

    $.ajax({
        type: "PATCH",
        url: "/status/updateUser",
        contentType: "application/json; charset=utf-8",
        traditional : true,
        data: JSON.stringify({userNumber: userNumber, userStatus: userStatus}),
        success: function() {
            alert("변경 성공");
        },
        error: function() {
            alert("변경 실패");
        }
    });
}
```

</details>

## 📷view

<details>

<summary>회원 관리</summary>

![스크린샷 2023-08-07 145701](https://github.com/truelovekis/NewLightProject/assets/126245385/116f2256-d485-4e60-beb9-e11ebdb71350)

</details>

<details>

<summary>게시판 관리</summary>

![스크린샷 2023-08-07 145710](https://github.com/truelovekis/NewLightProject/assets/126245385/b1acd2b1-2a57-4e8b-b38d-2f97462a0682)

</details>

<details>

<summary>포인트 관리</summary>

![스크린샷 2023-08-07 145719](https://github.com/truelovekis/NewLightProject/assets/126245385/81b9ed44-dd29-40b4-ba45-ed54192a0398)

</details>

<details>

<summary>게시판 신고</summary>

![스크린샷 2023-08-07 145726](https://github.com/truelovekis/NewLightProject/assets/126245385/a9c9e669-493c-4982-984b-d42b5e24bb15)

</details>

## 🎥gif
<details>
<summary>관리자 전체 흐름</summary>

<img src="https://github.com/truelovekis/NewLightProject/assets/126245385/578f679d-e348-438e-9934-41aabea0e96c" width= 600px/>

</details>