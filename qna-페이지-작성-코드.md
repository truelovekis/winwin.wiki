📌**qna 페이지**
<hr>

**전문적인 지식 및 정보를 소유한 다양한 분야의 전문가들과 직접 소통하며 정보를 얻을 수 있는 페이지입니다.**

# **✔️기능**

<태그 기능>
- 작성 페이지에서 질문하고 싶은 내용과 관련된 태그를 선택해서 질문할 할 수 있는 기능
- 목록 페이지에서 태그를 선택하여 관련된 내용만 조회되게 할 수 있는 기능

# 💻code

## controller

<details>
<summary>QnaController</summary>

```java
@Controller
@RequestMapping("/qna/*")
@RequiredArgsConstructor
public class QnaController {

    private final QnaService qnaService;
    private final QnaGoodService qnaGoodService;
    private final QnaCommentService qnaCommentService;
    private final QnaCommentUdService qnaCommentUdService;

    @GetMapping("/read")
    public String qnaRead(Long qnaNumber, Model model, HttpServletRequest req){

        Long userNumber = (Long)req.getSession().getAttribute("userNumber");

        QnaVo qnaVo = qnaService.findQna(qnaNumber);

        QnaCommentVo qnaCommentVo = new QnaCommentVo();
        qnaCommentVo.setSessionUserNumber(userNumber);
        qnaCommentVo.setQnaNumber(qnaNumber);

        QnaProfileVo selectUserProfile = qnaService.selectUserProfile(qnaVo.getUserNumber());
        model.addAttribute("qnaProfile", selectUserProfile);

        List<QnaCommentVo> qnaCommentVoList = qnaCommentService.findQnaCommentUdList(qnaCommentVo);

        qnaService.upQnaCnt(qnaNumber);

        int commentCnt = qnaService.commentCnt(qnaNumber);
        QnaGoodDto qnaGoodDto = new QnaGoodDto();
        qnaGoodDto.setQnaNumber(qnaNumber);
        qnaGoodDto.setUserNumber(userNumber);
        Long likeStatus = qnaGoodService.findQnaLike(qnaGoodDto);
        int qnaLikeCnt = qnaGoodService.likeQnaCnt(qnaGoodDto);
        qnaVo.setQnaNumber(qnaNumber);

        int commentAuth = 0;
        if(userNumber != null){
            commentAuth = qnaService.commentAuth(qnaVo.getQnaNumber(), userNumber);
        }
        model.addAttribute("commentAuth", commentAuth);
        model.addAttribute("qna", qnaVo);
        model.addAttribute("likeStatus", likeStatus);
        model.addAttribute("qnaLikeCnt", qnaLikeCnt);
        model.addAttribute("commentCnt", commentCnt);
        model.addAttribute("commentList", qnaCommentVoList);


        return "/qna/qnaRead";
    }

    @GetMapping("/write")
    public String qnaWrite(HttpServletRequest req, Model model){
        Long userNumber = (Long)req.getSession().getAttribute("userNumber");
//        QnaVo qnaVo = qnaService.findQna(qnaNumber);
//        model.addAttribute("qna", qnaVo);
        return userNumber == null? "/user/loginModal " : "/qna/qnaWrite";
    }


    @PostMapping("/write")
    public RedirectView qnaWriteOk(QnaDto qnaDto, @RequestParam("subList")List<Long> subList, HttpServletRequest req, RedirectAttributes redirectAttributes){
        Long userNumber = (Long)req.getSession().getAttribute("userNumber");
        qnaDto.setUserNumber(userNumber);
        qnaService.registerQna(qnaDto);
        System.out.println("=========="+qnaDto);
        QsBridgeDto qsBridgeDto = new QsBridgeDto();

        for(Long subNum : subList){
            qsBridgeDto.setQnaNumber(qnaDto.getQnaNumber());
            qsBridgeDto.setSubNumber(subNum);
            qnaService.registerQs(qsBridgeDto);
        }
        redirectAttributes.addFlashAttribute("qnaNumber", qnaDto.getQnaNumber());
        return new RedirectView("/qna/list");
    }

    @GetMapping("/list")
    public String qnaList(Model model, HttpServletRequest req) {
//        List<QnaVo> qnaList = qnaService.findQnaList();
        Long userNumber = (Long)req.getSession().getAttribute("userNumber");


        if(userNumber != null){
            QnaProfileVo selectUserProfile = qnaService.selectUserProfile(userNumber);
            model.addAttribute("qnaProfile", selectUserProfile);
        }


        return "/qna/qna";
    }

    // 삭제
    @GetMapping("/removeQna")
    public RedirectView removeQna(Long qnaNumber, RedirectAttributes redirectAttributes){

        qnaService.removeQs(qnaNumber);
//        qnaCommentService.remove(commentNumber);
        qnaService.removeQna(qnaNumber);
        return new RedirectView("/qna/list");
    }

    // 수정
    @GetMapping("/modify")
    public String modifyQna(Long qnaNumber, Model model){
        QnaVo qnaVo = qnaService.findQna(qnaNumber);
        model.addAttribute("qna", qnaVo);
        return "qna/qnaModify";
    }

    @PostMapping("/modify")
    public RedirectView modify(QnaDto qnaDto, Long qnaNumber, @RequestParam("subList") List<Long> subList, RedirectAttributes redirectAttributes){
        qnaService.removeQs(qnaNumber);
//        qnaService.registerQs(qsBridgeDto);
        qnaService.modifyQna(qnaDto);
        QsBridgeDto qsBridgeDto = new QsBridgeDto();

        for(Long subNum : subList){
            qsBridgeDto.setQnaNumber(qnaDto.getQnaNumber());
            qsBridgeDto.setSubNumber(subNum);
            qnaService.registerQs(qsBridgeDto);
        }

        redirectAttributes.addAttribute("qnaNumber", qnaDto.getQnaNumber());
        return new RedirectView("/qna/read");
    }


}
```
</details>

## Service

<details>
<summary>QnaService</summary>

```java
@Service
@RequiredArgsConstructor
@Transactional
public class QnaService {
    private final QnaMapper qnaMapper;
    private final QnaCommentService qnaCommentService;
    private final QnaGoodMapper qnaGoodMapper;
    private final QnaCommentUdMapper qnaCommentUdMapper;

    // 글 등록
    public void registerQna(QnaDto qnaDto){
        if (qnaDto == null) {
            throw new IllegalArgumentException("게시판 정보가 없습니다.");
        }
        qnaMapper.insertQna(qnaDto);
    }

    // 카테고리 넣기
    public void registerQs(QsBridgeDto qsBridgeDto){
        if (qsBridgeDto == null) {
            throw new IllegalArgumentException("카테고리 정보가 없습니다.");
        }
        qnaMapper.insertQs(qsBridgeDto);
    }

    // 리스트 전체 조회하기
    @Transactional(readOnly = true)
    public List<QnaVo> findQnaList(Criteria criteria, List<Integer> cateList){return qnaMapper.selectQna(criteria, cateList);}

    //카테고리 조회하기
//    @Transactional(readOnly = true)
//    public List<QnaVo> findSubList(Long qnaNumber) {
//        return qnaMapper.selectSub(qnaNumber);
//    }

    // 조회
    @Transactional(readOnly = true)
    public QnaVo findQna(Long qnaNumber){
        if(qnaNumber == null){
            throw new IllegalArgumentException("게시물 번호 누락");
        }
        return Optional.ofNullable(qnaMapper.selectQnaByQnaNumber(qnaNumber))
                .orElseThrow(()->{throw new IllegalArgumentException("존재하지 않는 게시물 번호"); });
    }

    // 삭제
    public void removeQna(Long qnaNumber){
        if (qnaNumber == null){
            throw new IllegalArgumentException("게시물 번호 누락");
        }
        qnaCommentUdMapper.deleteForQna(qnaNumber);
        qnaGoodMapper.deleteForQna(qnaNumber);
        qnaCommentService.removeQna(qnaNumber);
        qnaMapper.deleteQna(qnaNumber);
    }

    // 태그 삭제
    public void removeQs(Long qnaNumber){
        if (qnaNumber == null){
            throw new IllegalArgumentException("게시물 번호 누락");
        }

        qnaMapper.deleteQs(qnaNumber);
    }

    // 게시글 수정
    public void modifyQna(QnaDto qnaDto){
        if( qnaDto == null){

            throw new IllegalArgumentException("게시물 수정 정보 누락");
        }
        qnaMapper.updateQna(qnaDto);
    }

    // 태그 수정
//    public void modifyQs(QsBridgeDto qsBridgeDto){
//        if(qsBridgeDto == null){
//            throw new IllegalArgumentException("게시물 수정 정보 누락");
//        }
//        qnaMapper.updateQs(qsBridgeDto);
//    }

    // 조회수
    public int upQnaCnt(Long qnaNumber) {
        if(qnaNumber == null){
            throw new IllegalArgumentException("게시물 번호 누락");
        }
        return qnaMapper.upQna(qnaNumber);
    }

    // 댓글 수
    public int commentCnt(Long qnaNumber){
        if(qnaNumber == null){
            throw new IllegalArgumentException("댓글 번호 누락");
        }
        return qnaMapper.commentCnt(qnaNumber);
    }
    // 댓글 수
    public int commentAuth(Long qnaNumber, Long userNumber){
            if(qnaNumber == null || userNumber == null){
            throw new IllegalArgumentException("정보 누락");
        }
        return qnaMapper.commentAuth(qnaNumber, userNumber);
    }

    // 프로필 조회
//    public List<QnaProfileVo> registerProfile(Long userNumber){
//        return qnaMapper.selectUserProfile(userNumber);
//    }
    public QnaProfileVo selectUserProfile(Long userNumber){
        return qnaMapper.selectUserProfile(userNumber);
    }

    //    나눔 페이지 무한스크롤
    public List<QnaVo> findListPage(QnaVo qnaVo){
        if(qnaVo == null){
            throw new IllegalArgumentException("페이지 처리에 필요한 정보가 누락되었습니다.");
        }

        return qnaMapper.selectQnaScroll(qnaVo);
    }

    //    나눔 메인페이지 갯수 구하기
    public int findTotal(){

        return qnaMapper.selectTotal();
    }
}

```
</details>

## Mapper.xml

<details>
<summary>QnaMapper.xml</summary>

```java

<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE mapper PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN" "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<mapper namespace="com.example.winwin.mapper.board.QnaMapper">
    <!--  qna 글 등록하기  -->
    <insert id="insertQna">
        <selectKey keyProperty="qnaNumber" order="BEFORE" resultType="long">
            SELECT SEQ_QNA.NEXTVAL FROM DUAL
        </selectKey>
        insert into QNA(QNA_NUMBER, QNA_TITLE, QNA_CONTENT, USER_NUMBER)
        values (#{qnaNumber}, #{qnaTitle}, #{qnaContent}, #{userNumber})
    </insert>

    <insert id="insertQs">
        insert into QS_BRIDGE (QNA_NUMBER, SUB_NUMBER)
        values (#{qnaNumber}, #{subNumber})
    </insert>

    <select id="selectQna" resultType="qnaVo">
        SELECT QNA_NUMBER, QNA_TITLE, QNA_CONTENT, QNA_DATE, QNA_CNT, USER_NUMBER, SUB_NAMES,
        QNA_LIKE_CNT, COMMENT_CNT
        FROM (
            SELECT ROWNUM AS RNUM, QNA_NUMBER, QNA_TITLE, QNA_CONTENT, QNA_DATE, QNA_CNT, USER_NUMBER, SUB_NAMES,
            QNA_LIKE_CNT, COMMENT_CNT
            FROM (
                SELECT Q.QNA_NUMBER, QNA_TITLE, QNA_CONTENT, QNA_DATE, QNA_CNT, USER_NUMBER,
                SUB_NAMES,
                (SELECT COUNT(QG.QNA_NUMBER) FROM QNA_GOOD QG WHERE Q.QNA_NUMBER = QG.QNA_NUMBER) AS QNA_LIKE_CNT,
                (SELECT COUNT(QC.QNA_NUMBER) FROM QNA_COMMENT QC WHERE Q.QNA_NUMBER = QC.QNA_NUMBER) AS COMMENT_CNT
                FROM QNA Q JOIN (
                    SELECT QNA_NUMBER, LISTAGG(SC.SUB_NAME, ',') WITHIN GROUP(ORDER BY QB.SUB_NUMBER) AS SUB_NAMES
                    FROM QS_BRIDGE QB JOIN SUB_CATEGORY SC
                    ON QB.SUB_NUMBER = SC.SUB_NUMBER
                    <if test="cateList != null and cateList.size != 0">
                        WHERE QB.SUB_NUMBER IN
                        <foreach collection="cateList" open="(" close=")" index="index" separator="," item="cate">
                            #{cate}
                        </foreach>
                    </if>
                    GROUP BY QNA_NUMBER
                ) S1
                ON Q.QNA_NUMBER = S1.QNA_NUMBER
                WHERE Q.QNA_STATUS != '0'
                ORDER BY Q.QNA_NUMBER DESC
            )
            <![CDATA[
            WHERE ROWNUM <= #{criteria.page} * #{criteria.amount}
            ]]>
        )
        WHERE RNUM > (#{criteria.page} - 1) * #{criteria.amount}
    </select>

    <select id="selectTotal" resultType="_int">
        SELECT COUNT(QNA_NUMBER) FROM QNA
    </select>

    <!-- QNA 상세페이지-->
    <select id="selectQnaByQnaNumber" resultType="qnaVo">
        SELECT qna_number, QNA_TITLE, QNA_CNT, QNA_CONTENT, USER_NICKNAME, GRADE_NAME, USER_BELONG, Q.USER_NUMBER, TO_CHAR(QNA_DATE, 'YYYY-MM-DD') AS QNA_DATE
        FROM QNA Q
                 JOIN WW_USER WU on Q.qna_number = #{qnaNumber} AND Q.USER_NUMBER = WU.USER_NUMBER
                 JOIN GRADE G on WU.USER_GRADE = G.GRADE_NUMBER
    </select>

    <!--  게시글 태그 삭제&입력(수정)  -->
    <delete id="deleteQna">
        DELETE FROM qna
        WHERE QNA_NUMBER = #{qnaNumber}
    </delete>
    <delete id="deleteQs">
        DELETE FROM QS_BRIDGE
        WHERE QNA_NUMBER = #{qnaNumber}
    </delete>

    <!--  게시글 수정  -->
    <update id="updateQna">
        update qna
        set qna_title = #{qnaTitle}, qna_content = #{qnaContent}, qna_date = sysdate
        where qna_number = #{qnaNumber}
    </update>

    <!--  조회수  -->
    <update id="upQna">
        UPDATE QNA
        SET QNA_CNT = QNA_CNT+1
        WHERE QNA_NUMBER = #{qnaNumber}
    </update>

    <!--  댓글 조회수  -->
    <select id="commentCnt">
        SELECT COUNT(*)
        FROM QNA_COMMENT
        WHERE QNA_NUMBER = #{qnaNumber}
    </select>

    <select id="commentAuth">
        SELECT COUNT(*) FROM MENTOR MT
        WHERE USER_NUMBER = #{userNumber}
          AND SUB_NUMBER IN
              (
                  SELECT QB.SUB_NUMBER
                  FROM QS_BRIDGE QB
                  WHERE QB.QNA_NUMBER = #{qnaNumber})
    </select>

    <!-- qna(로그인시) 프로필 조회 -->
    <select id="selectUserProfile" resultType="QnaProfileVo">
        SELECT P.PFP_SYSTEM_NAME, P.PFP_UUID, U.USER_NICKNAME, G.GRADE_NAME, U.USER_POSITION
        FROM WW_USER U
        LEFT OUTER JOIN USER_PFP P
        ON U.USER_NUMBER = P.USER_NUMBER
        LEFT OUTER JOIN MENTOR M
        ON U.USER_NUMBER = M.USER_NUMBER
        LEFT OUTER JOIN GRADE G
        ON U.USER_GRADE = G.GRADE_NUMBER
        <if test="userNumber  != null ">
            WHERE U.USER_NUMBER = #{userNumber}
        </if>
    </select>

</mapper>
```
</details>


## javaScript

<details>
<summary>qna.js</summary>

```js
// let $likeUp = $('.bi-hand-thumbs-up');
// let $likeDown = $('.bi-hand-thumbs-up-fill');
//
// let $shareLike = $('.share-like');
//
// $likeUp.on('click', function(){
//     $(this).parents('.user').find('.bi-hand-thumbs-up-fill').show();
//     $(this).parents('.user').find('.bi-hand-thumbs-up').hide();
// });
//
// $likeDown.on('click', function(){
//     $(this).parents('.user').find('.bi-hand-thumbs-up-fill').hide();
//     $(this).parents('.user').find('.bi-hand-thumbs-up').show();
// });

//모달창
//=================
// 모달창 구현 영역
//=================
$(function () {
    $(".pfp-main-btn").click(function () {
        $(".modal-container").fadeIn();
    });
});

// 모달창이 나타났을 때 스크롤 제거
$(".pfp-main-btn").on("click", function () {
    $(".modal-container").removeClass("none");
    $('body').css('overflow', 'hidden');
});

// 검은 화면 누르면 모달창 제거
$(".modal-container").on("click", function (e) {
    if ($(e.target).hasClass("modal-container")) {
        $(".modal-container").addClass("none");
        $('body').css('overflow', 'auto');
        modalSetUp2();
    }
});

function modalSetUp2(){
    $('.modal-wrap>div').addClass('none');
    $('.modal-wrap>button').addClass('none');
    $('.modal-wrap>div').removeClass('disappear');
    $('.login-box').removeClass('none');
    $('.login-end').removeClass('none');
    $('.login-box').removeClass('disappear');
    $current = $('.login-box');
    $next = null;
    $('.form-reset')[0].reset();
}


// 태그 필터
// 셀렉트 박스 클릭 이벤트
$('.qna-select').on('click', function (){
    let $optionBox = $(this).find('.qna-option__box');
    if($optionBox.css('display') == 'none'){
        $optionBox.show();
    }else{
        $optionBox.hide();
    }
});

// 옵션 클릭 이벤트
$('.qna-option__box').on('click', '.qna-option', function (){
    let $selectedValue = $(this).closest('.qna-select').find('.qna-selected-value');
    $selectedValue.text($(this).text());

    let $ul = $(this).closest('ul');

    if($ul.hasClass('qna-first-option-box')){
        if($(this).val() == 1){
            getCertificationJ2();
        }else {
            getCertificationH2();
        }
    }else if($ul.hasClass('qna-second-job-box')){
        getCertificationSub2($(this).val());
    }else if($ul.hasClass('qna-third-job-box')){

        for(let i=0; i<$('.qna-select-tag').length ; i++){
            if($('.qna-select-tag').eq(i).text().trim() == '@' + $(this).text().trim()){
                return;
            }
        }

        if($('.qna-select-tag').length > 9){
            return;
        }

        let subName = $(this).text();
        let value = $(this).val();
        console.log(value);
        $('.qna-tag-wrap').append(`
                                <div class="qna-select-tag">@${subName}
                                 <input type="hidden" class="qna-input" name="subNumber" value="${value}"/>
                             </div>`);
        cateList.push(value);
        $('.category-qna').html('');
        page = 1;
        getListPage({page: page}, appendList, showError)
    }
});

$(".qna-tag-wrap").on("click", ".qna-select-tag", function () {
    $(this).detach();
    cateList = [];

    $('.qna-input').each((i,obj) => {
        cateList.push($(obj).val());
    });

    $('.category-qna').html('');
    page = 1;
    getListPage({page: page}, appendList, showError);
});

function makeCertiOptionList2(result){
    let htmlTags = '';

    result.forEach(obj => {
        htmlTags += `<li class="qna-option" value="${obj.mainCode}">${obj.mainName ? obj.mainName : obj.subName}</li>`;
    });

    return htmlTags
}

function makeCertiSubOptionList2(result){
    let htmlTags = '';

    result.forEach(obj => {
        htmlTags += `<li class="qna-option" value="${obj.subNumber}">${obj.mainName ? obj.mainName : obj.subName}</li>`;
    });

    return htmlTags
}

function getCertificationSub2(mainCode){
    $.ajax({
        url: '/category/subCategory',
        type: 'get',
        data: {mainCode: mainCode},
        dataType: 'json',
        success: function (result) {
            console.log(result)
            $('.qna-third-job-box').html(makeCertiSubOptionList2(result));
        }
    });
}

function getCertificationH2(){
    $.ajax({
        url: "/category/categoryH",
        type: "get",
        dataType : 'json',
        success: function (result) {
            console.log(result);
            $('.qna-second-job-box').html(makeCertiOptionList2(result));
        },
    });
}

function getCertificationJ2(){
    $.ajax({
        url: "/category/categoryJ",
        type: "get",
        dataType : 'json',
        success: function (result) {
            console.log(result);
            $('.qna-second-job-box').html(makeCertiOptionList2(result));
        },
    });
}






// ========================================================
// 무한 스크롤
//===============
//무한 스크롤 페이징
//===============

let page = 1;
let cateList = [];
//
getListPage({page: page}, appendList, showError);

$(window).on('scroll', function () {
    console.log(Math.round($(window).scrollTop()));
    if (Math.floor($(window).scrollTop()) == $(document).height() - $(window).height() || Math.ceil($(window).scrollTop()) == $(document).height() - $(window).height()) {
        console.log(++page)
        console.log("====================================")
        getListPage({page: page}, appendList, showError);
    }
});

function getListPage(pageInfo, appendList, error) {
    console.log(cateList)
    $.ajax({
        url: `/qnaPage/list2/${pageInfo.page}`,
        type: 'get',
        dataType: 'json',
        data : {cateList : cateList},
        traditional : true,
        success: function (result) {
            console.log(result)
            if (appendList) {
                appendList(result);
            }
        },
        error: error

    });
}

function appendList(map) {
    let text = '';

    map.qnaList.forEach(qnaVoList => {
        text += `
      <!-- 게시글 리스트 -->
     
      <div class="qna-main-content" onclick="location.href='/qna/read?qnaNumber=${qnaVoList.qnaNumber}';">
        <div class="tag-list-wrap">
        `

        for(let i=0; i<qnaVoList.subNameList.length; i++){
            text +=  `<div  class="user-identity hsc">${qnaVoList.subNameList[i]}</div>`;
        }

        text += `
            </div>
            <div class="qna-title">
<!--              <a href="/qna/read?qnaNumber=${qnaVoList.qnaNumber}">-->
                <span class="qna-q">Q.</span><h3 class="qna-title-h3">${qnaVoList.qnaTitle}</h3>
<!--                </a>-->
              </div>
            <div class="qna-content">${qnaVoList.qnaContent}</div>
            <div class="user">
              <div class="qna-img">
                <div class="qna-cnt"><svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" fill="rgb(148, 155, 160)" class="bi bi-eye" viewBox="0 0 16 16">
                  <path d="M16 8s-3-5.5-8-5.5S0 8 0 8s3 5.5 8 5.5S16 8 16 8zM1.173 8a13.133 13.133 0 0 1 1.66-2.043C4.12 4.668 5.88 3.5 8 3.5c2.12 0 3.879 1.168 5.168 2.457A13.133 13.133 0 0 1 14.828 8c-.058.087-.122.183-.195.288-.335.48-.83 1.12-1.465 1.755C11.879 11.332 10.119 12.5 8 12.5c-2.12 0-3.879-1.168-5.168-2.457A13.134 13.134 0 0 1 1.172 8z"/>
                  <path d="M8 5.5a2.5 2.5 0 1 0 0 5 2.5 2.5 0 0 0 0-5zM4.5 8a3.5 3.5 0 1 1 7 0 3.5 3.5 0 0 1-7 0z"/>
                </svg>
                  <span class="cnt-cnt">${qnaVoList.qnaCnt}</span>
                </div>
                <div class="qna-good">
                  <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" fill="rgb(148, 155, 160)" class="bi bi-hand-thumbs-up" viewBox="0 0 16 16">
                    <path d="M8.864.046C7.908-.193 7.02.53 6.956 1.466c-.072 1.051-.23 2.016-.428 2.59-.125.36-.479 1.013-1.04 1.639-.557.623-1.282 1.178-2.131 1.41C2.685 7.288 2 7.87 2 8.72v4.001c0 .845.682 1.464 1.448 1.545 1.07.114 1.564.415 2.068.723l.048.03c.272.165.578.348.97.484.397.136.861.217 1.466.217h3.5c.937 0 1.599-.477 1.934-1.064a1.86 1.86 0 0 0 .254-.912c0-.152-.023-.312-.077-.464.201-.263.38-.578.488-.901.11-.33.172-.762.004-1.149.069-.13.12-.269.159-.403.077-.27.113-.568.113-.857 0-.288-.036-.585-.113-.856a2.144 2.144 0 0 0-.138-.362 1.9 1.9 0 0 0 .234-1.734c-.206-.592-.682-1.1-1.2-1.272-.847-.282-1.803-.276-2.516-.211a9.84 9.84 0 0 0-.443.05 9.365 9.365 0 0 0-.062-4.509A1.38 1.38 0 0 0 9.125.111L8.864.046zM11.5 14.721H8c-.51 0-.863-.069-1.14-.164-.281-.097-.506-.228-.776-.393l-.04-.024c-.555-.339-1.198-.731-2.49-.868-.333-.036-.554-.29-.554-.55V8.72c0-.254.226-.543.62-.65 1.095-.3 1.977-.996 2.614-1.708.635-.71 1.064-1.475 1.238-1.978.243-.7.407-1.768.482-2.85.025-.362.36-.594.667-.518l.262.066c.16.04.258.143.288.255a8.34 8.34 0 0 1-.145 4.725.5.5 0 0 0 .595.644l.003-.001.014-.003.058-.014a8.908 8.908 0 0 1 1.036-.157c.663-.06 1.457-.054 2.11.164.175.058.45.3.57.65.107.308.087.67-.266 1.022l-.353.353.353.354c.043.043.105.141.154.315.048.167.075.37.075.581 0 .212-.027.414-.075.582-.05.174-.111.272-.154.315l-.353.353.353.354c.047.047.109.177.005.488a2.224 2.224 0 0 1-.505.805l-.353.353.353.354c.006.005.041.05.041.17a.866.866 0 0 1-.121.416c-.165.288-.503.56-1.066.56z"/>
                  </svg>
                  <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" fill="rgb(148, 155, 160)" class="bi bi-hand-thumbs-up-fill hide" viewBox="0 0 16 16" style="color : #1b5192;">
                    <path d="M6.956 1.745C7.021.81 7.908.087 8.864.325l.261.066c.463.116.874.456 1.012.965.22.816.533 2.511.062 4.51a9.84 9.84 0 0 1 .443-.051c.713-.065 1.669-.072 2.516.21.518.173.994.681 1.2 1.273.184.532.16 1.162-.234 1.733.058.119.103.242.138.363.077.27.113.567.113.856 0 .289-.036.586-.113.856-.039.135-.09.273-.16.404.169.387.107.819-.003 1.148a3.163 3.163 0 0 1-.488.901c.054.152.076.312.076.465 0 .305-.089.625-.253.912C13.1 15.522 12.437 16 11.5 16H8c-.605 0-1.07-.081-1.466-.218a4.82 4.82 0 0 1-.97-.484l-.048-.03c-.504-.307-.999-.609-2.068-.722C2.682 14.464 2 13.846 2 13V9c0-.85.685-1.432 1.357-1.615.849-.232 1.574-.787 2.132-1.41.56-.627.914-1.28 1.039-1.639.199-.575.356-1.539.428-2.59z"/>
                  </svg>
                  <span class="good-cnt">${qnaVoList.qnaLikeCnt}</span></div>
                <div class="qna-comment">
                  <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" fill="rgb(148, 155, 160)" class="bi bi-chat-dots" viewBox="0 0 16 16">
                    <path d="M5 8a1 1 0 1 1-2 0 1 1 0 0 1 2 0zm4 0a1 1 0 1 1-2 0 1 1 0 0 1 2 0zm3 1a1 1 0 1 0 0-2 1 1 0 0 0 0 2z"/>
                    <path d="m2.165 15.803.02-.004c1.83-.363 2.948-.842 3.468-1.105A9.06 9.06 0 0 0 8 15c4.418 0 8-3.134 8-7s-3.582-7-8-7-8 3.134-8 7c0 1.76.743 3.37 1.97 4.6a10.437 10.437 0 0 1-.524 2.318l-.003.011a10.722 10.722 0 0 1-.244.637c-.079.186.074.394.273.362a21.673 21.673 0 0 0 .693-.125zm.8-3.108a1 1 0 0 0-.287-.801C1.618 10.83 1 9.468 1 8c0-3.192 3.004-6 7-6s7 2.808 7 6c0 3.193-3.004 6-7 6a8.06 8.06 0 0 1-2.088-.272 1 1 0 0 0-.711.074c-.387.196-1.24.57-2.634.893a10.97 10.97 0 0 0 .398-2z"/>
                  </svg>
                  <span class="comment-cnt">${qnaVoList.commentCnt}</span></div>
              </div>
              <div class="qna-date">${qnaVoList.qnaDate}</div>
            </div>
          </div>
      
      
      <input type="hidden" class="qna-number" value="${qnaVoList.qnaNumber}">`;
        <!-- 리스트 끝! -->
    });
    $('.category-qna').append(text);
}

function showError(a, b, c) {
    // console.error(c);
}

// function timeForToday(value){
//     // new Date() 현재 날짜와 시간
//     const today = new Date();
//     const timeValue = new Date(value);
//
//     console.log(today);
//     console.log(timeValue);
//
//     // Math.floor()는 소수점을 내림 처리 해준다.
//     // getTime()은 1970년 01/01 을 기준으로 지금까지 몇 ms가 지났는지 알려준다.
//     const betweenTime = Math.floor((today.getTime() - timeValue.getTime()) / 1000 / 60);
//
//     console.log(betweenTime);
//
//     if(betweenTime < 1) { return "방금 전"; }
//     if(betweenTime < 60) {
//         return `${betweenTime}분 전`;
//     }
//
//     const betweenTimeHour = Math.floor(betweenTime / 60);
//     if(betweenTimeHour < 24){
//         return `${betweenTimeHour}시간 전`;
//     }
//
//     const betweenTimeDay = Math.floor(betweenTime / 60 / 24);
//     if(betweenTimeDay < 365){
//         return `${betweenTimeDay}일 전`;
//     }
//
//     return `${Math.floor(betweenTimeDay / 365)}년 전`;
// }
```

</details>

<details>
<summary>qnaRead.js</summary>

```js


$('.qna-remove-btn').on('click', function (){
    let qnaNumber = $('.qna-num').val();
    window.location.href = '/qna/removeQna?qnaNumber=' + qnaNumber;

    //  참고 : post방식으로 요청 보내기
    // let obj = document.createElement('input');
    // obj.setAttribute('type', 'hidden');
    // obj.setAttribute('name', 'boardNumber');
    // obj.setAttribute('value', boardNumber);
    // let f = document.createElement('form');
    // f.appendChild(obj);
    // f.setAttribute('method', 'post');
    // f.setAttribute('action', '/board/remove');
    //
    // document.body.appendChild(f);
    // f.submit();
})

$('.qna-modify-btn').on('click', function (){
    // let subNumber = $('.sub-num').val();
    let qnaNumber = $('.qna-num').val();
    window.location.href = '/qna/modify?qnaNumber=' + qnaNumber;
})

// function fn_modify(qnaNumber){
//     if(confirm("정말 수정하시겠습니까?")){
//         location.href = "/community/modify?qnaNumber="+qnaNumber;
//     }
// }




//====================================게시글 좋아요 싫어요 버튼 구현 영역

// let $goodBtn = $('.good-btn');
// $goodBtn.on('click', function(){
//     $(this).closest('.good-btn').find('.bi-hand-thumbs-up-fill').toggleClass('hide');
//     $(this).closest('.good-btn').find('.bi-hand-thumbs-up').toggleClass('hide');
// });

let $goodBtn = $('.good-btn');
$goodBtn.on('click', function(){
    if (loginNumber == null) {
        $(this).closest('.good-btn').find('.bi-hand-thumbs-up-fill').toggleClass('hide');
        $(this).closest('.good-btn').find('.bi-hand-thumbs-up').toggleClass('hide');
    }
});




// 게시글 좋아요 로직

let likeval = $('.good-btn').data('num'); // 좋아요 상태
let userNumber = $('.user-num').val();
console.log('userNumber'+'====================================');
let qnaNumber = $('.qna-num').val();

$('.good-btn').click(function() {
    let objTxt = $(this).closest(".first").find(".likeCnt>p");
    if(session_check()) {
        if (likeval == 0) {
            likeval = 1; // 좋아요 추가
            objTxt.text(objTxt.text()*1+1);
        } else if (likeval == 1) {
            likeval = 0; // 좋아요 취소
            objTxt.text(objTxt.text()*1-1);
        }

        console.log('===================' + likeval + '==================================');

        //  나머지 게시글 좋아요 AJAX 요청 코드
        $.ajax({
            type: likeval == 1 ? 'post' : 'delete',
            url: likeval == 1 ? '/qnaLikes/qnaLikeUp' : '/qnaLikes/qnaLikeDown',
            contentType: 'application/json',
            data: JSON.stringify({
                "qnaNumber": qnaNumber,
                "userNumber": userNumber
            }),
            success: function (data) {
                $('.good-btn').data('num', likeval);
                console.log($('.good-btn').data('num'));
                if (likeval == 0) {
                    $('.good').find('.bi-hand-thumbs-up-fill').addClass('hide');
                    $('.good').find('.bi-hand-thumbs-up').removeClass('hide');
                } else if (likeval == 1) {
                    $('.good').find('.bi-hand-thumbs-up-fill').removeClass('hide');
                    $('.good').find('.bi-hand-thumbs-up').addClass('hide');
                }
            }
        });
    }
});







// ===========================================================================================
// ===========================================================================================

// 리플 작성 완료 처리

// const qnaNumber = $('.qna-num').val();

$('.commentBtn').on('click', function(){
    let content = $('.comment1').val().trim();
    // let cnt = $('.').val();
    console.log(content);
    if(content == ''){
        alert("댓글 내용을 입력해주세요.")
        return;
    }


    let commentObj = {
        commentContent : content,
        qnaNumber : qnaNumber
    }

    register(commentObj, function(){
        getList(qnaNumber, showComment, showError);
        // getView(commentNumber, findComment, findError);
    }, showError);

    $('.comment1').val('');
});

function register(commentObj, callback, error){
    $.ajax({
        url : "/qnaComments/comment",
        type : "post",
        data : JSON.stringify(commentObj),
        contentType : 'application/json; charset=utf-8',
        success : function (){
            if(callback){
                callback();
            }
        },
        error: error
    });
    console.log(commentObj);

}

function getList(qnaNumber, callback, error){
    $.ajax({
        url : `/qnaComments/list/${qnaNumber}`,
        type : 'get',
        dataType : 'json',
        success : function (result){
            console.log("~~~~~getList~~~~~");
            console.log(result);
            console.log("~~~~~getList~~~~~");
            if (callback){
                callback(result);
            }
        },
        error : error
    });
}

function getView(commentNumber, callback, error){
    $.ajax({
        url : `/qnaComments/${commentNumber}`,
        type : 'get',
        dataType : 'json',
        success : function (result){
            if(callback){
                callback(result);
            }
        },
        error : error
    });
}


function showComment(replies) {
    console.log("~~~~~showComment~~~~~");
    console.log(replies);
    console.log("~~~~~showComment~~~~~");
    let text = '';

    replies.forEach(r => {
        text += `<div class="commentAi" data-num="${r.commentNumber}">
         <input type="hidden" class="comment-num" value="${r.commentNumber}">
          <div class="profil">`;

        if(r.pfpUuid == null || r.pfpUuid == ""){
            text += `<img src="../../img/profile-basic.png" class="userpfp"/>`;
        }else{
            text += `<img class="img-box" style="background-image: url(/profile/${r.pfpUuid}_${r.pfpSystemName})"/>`;
        }
        text += `    
            <div class="Commento">
                <p class="pfp-nickname">${r.userNickname}</p>
                <span class="pfp-text">Lv.</span><span class="pfp-text">${r.gradeName}</span>
            </div>
            <div class="dropdown2">
              <button class="dropbtn2">
                <span class="dropbtn_icon2"> <svg data-v-bd9f2bcc="" data-v-3035bc76="" width="24" height="24" fill="black" xmlns="http://www.w3.org/2000/svg" class="c-Applicatio c-icon" style="fill: rgb(148, 155, 160);"><circle data-v-bd9f2bcc="" cx="12" cy="5.5" r="1.5"></circle><circle data-v-bd9f2bcc="" cx="12" cy="12" r="1.5"></circle><circle data-v-bd9f2bcc="" cx="12" cy="18.5" r="1.5"></circle></svg></span>
              </button>`;

        if(r.userNumber == loginNumber){
            text += `
         <div class="dropdown-content2">
                <a href="javascript:void(0)" class="btn-modify">수정</a>
                <a href="javascript:void(0)" class="btn-remove">삭제</a>
              </div>`;
        }else if(r.userNumber != loginNumber){
            text += `
         <div class="dropdown-content2">
                <a href="javascript:void(0)" class="police-btn">신고</a>
              </div>`;
        }
        text +=`
            </div>
          </div>
<!--          <div class="description"><p>${r.userBelong}</p></div>-->
          <div class="Aicontent">${r.commentContent}</div> `;
        if(r.userNumber != loginNumber) {
            text += `<div class="answer">
            <div class="answer-box"></div>
            <div class="answer-box-comment"><p>답변이 도움이 되었나요?</p></div>
            <div class="comment-goodorbad">
              <button class="comment-good" type="button" data-udstatus="${r.udStatus}">
                <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" fill="currentColor" class="bi bi-hand-thumbs-up ${r.udStatus === 'x' || r.udStatus === 'd' ? '' : 'hide'}" viewBox="0 0 16 16">
                  <path d="M8.864.046C7.908-.193 7.02.53 6.956 1.466c-.072 1.051-.23 2.016-.428 2.59-.125.36-.479 1.013-1.04 1.639-.557.623-1.282 1.178-2.131 1.41C2.685 7.288 2 7.87 2 8.72v4.001c0 .845.682 1.464 1.448 1.545 1.07.114 1.564.415 2.068.723l.048.03c.272.165.578.348.97.484.397.136.861.217 1.466.217h3.5c.937 0 1.599-.477 1.934-1.064a1.86 1.86 0 0 0 .254-.912c0-.152-.023-.312-.077-.464.201-.263.38-.578.488-.901.11-.33.172-.762.004-1.149.069-.13.12-.269.159-.403.077-.27.113-.568.113-.857 0-.288-.036-.585-.113-.856a2.144 2.144 0 0 0-.138-.362 1.9 1.9 0 0 0 .234-1.734c-.206-.592-.682-1.1-1.2-1.272-.847-.282-1.803-.276-2.516-.211a9.84 9.84 0 0 0-.443.05 9.365 9.365 0 0 0-.062-4.509A1.38 1.38 0 0 0 9.125.111L8.864.046zM11.5 14.721H8c-.51 0-.863-.069-1.14-.164-.281-.097-.506-.228-.776-.393l-.04-.024c-.555-.339-1.198-.731-2.49-.868-.333-.036-.554-.29-.554-.55V8.72c0-.254.226-.543.62-.65 1.095-.3 1.977-.996 2.614-1.708.635-.71 1.064-1.475 1.238-1.978.243-.7.407-1.768.482-2.85.025-.362.36-.594.667-.518l.262.066c.16.04.258.143.288.255a8.34 8.34 0 0 1-.145 4.725.5.5 0 0 0 .595.644l.003-.001.014-.003.058-.014a8.908 8.908 0 0 1 1.036-.157c.663-.06 1.457-.054 2.11.164.175.058.45.3.57.65.107.308.087.67-.266 1.022l-.353.353.353.354c.043.043.105.141.154.315.048.167.075.37.075.581 0 .212-.027.414-.075.582-.05.174-.111.272-.154.315l-.353.353.353.354c.047.047.109.177.005.488a2.224 2.224 0 0 1-.505.805l-.353.353.353.354c.006.005.041.05.041.17a.866.866 0 0 1-.121.416c-.165.288-.503.56-1.066.56z"/>
                </svg>
                <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" fill="currentColor" class="bi bi-hand-thumbs-up-fill ${r.udStatus === 'u' ? '' : 'hide'}" viewBox="0 0 16 16">
                  <path d="M6.956 1.745C7.021.81 7.908.087 8.864.325l.261.066c.463.116.874.456 1.012.965.22.816.533 2.511.062 4.51a9.84 9.84 0 0 1 .443-.051c.713-.065 1.669-.072 2.516.21.518.173.994.681 1.2 1.273.184.532.16 1.162-.234 1.733.058.119.103.242.138.363.077.27.113.567.113.856 0 .289-.036.586-.113.856-.039.135-.09.273-.16.404.169.387.107.819-.003 1.148a3.163 3.163 0 0 1-.488.901c.054.152.076.312.076.465 0 .305-.089.625-.253.912C13.1 15.522 12.437 16 11.5 16H8c-.605 0-1.07-.081-1.466-.218a4.82 4.82 0 0 1-.97-.484l-.048-.03c-.504-.307-.999-.609-2.068-.722C2.682 14.464 2 13.846 2 13V9c0-.85.685-1.432 1.357-1.615.849-.232 1.574-.787 2.132-1.41.56-.627.914-1.28 1.039-1.639.199-.575.356-1.539.428-2.59z"/>
                </svg>
              </button>추천
              <div class="empty-box3"></div>
              <button class="comment-bad" type="button" data-udstatus="${r.udStatus}">
                <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" fill="currentColor" class="bi bi-hand-thumbs-down ${r.udStatus === 'x' || r.udStatus === 'u' ? '' : 'hide'}" viewBox="0 0 16 16">
                  <path d="M8.864 15.674c-.956.24-1.843-.484-1.908-1.42-.072-1.05-.23-2.015-.428-2.59-.125-.36-.479-1.012-1.04-1.638-.557-.624-1.282-1.179-2.131-1.41C2.685 8.432 2 7.85 2 7V3c0-.845.682-1.464 1.448-1.546 1.07-.113 1.564-.415 2.068-.723l.048-.029c.272-.166.578-.349.97-.484C6.931.08 7.395 0 8 0h3.5c.937 0 1.599.478 1.934 1.064.164.287.254.607.254.913 0 .152-.023.312-.077.464.201.262.38.577.488.9.11.33.172.762.004 1.15.069.13.12.268.159.403.077.27.113.567.113.856 0 .289-.036.586-.113.856-.035.12-.08.244-.138.363.394.571.418 1.2.234 1.733-.206.592-.682 1.1-1.2 1.272-.847.283-1.803.276-2.516.211a9.877 9.877 0 0 1-.443-.05 9.364 9.364 0 0 1-.062 4.51c-.138.508-.55.848-1.012.964l-.261.065zM11.5 1H8c-.51 0-.863.068-1.14.163-.281.097-.506.229-.776.393l-.04.025c-.555.338-1.198.73-2.49.868-.333.035-.554.29-.554.55V7c0 .255.226.543.62.65 1.095.3 1.977.997 2.614 1.709.635.71 1.064 1.475 1.238 1.977.243.7.407 1.768.482 2.85.025.362.36.595.667.518l.262-.065c.16-.04.258-.144.288-.255a8.34 8.34 0 0 0-.145-4.726.5.5 0 0 1 .595-.643h.003l.014.004.058.013a8.912 8.912 0 0 0 1.036.157c.663.06 1.457.054 2.11-.163.175-.059.45-.301.57-.651.107-.308.087-.67-.266-1.021L12.793 7l.353-.354c.043-.042.105-.14.154-.315.048-.167.075-.37.075-.581 0-.211-.027-.414-.075-.581-.05-.174-.111-.273-.154-.315l-.353-.354.353-.354c.047-.047.109-.176.005-.488a2.224 2.224 0 0 0-.505-.804l-.353-.354.353-.354c.006-.005.041-.05.041-.17a.866.866 0 0 0-.121-.415C12.4 1.272 12.063 1 11.5 1z"/>
                </svg>
                <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" fill="currentColor" class="bi bi-hand-thumbs-down-fill ${r.udStatus === 'd' ? '' : 'hide'}" viewBox="0 0 16 16">
                  <path d="M6.956 14.534c.065.936.952 1.659 1.908 1.42l.261-.065a1.378 1.378 0 0 0 1.012-.965c.22-.816.533-2.512.062-4.51.136.02.285.037.443.051.713.065 1.669.071 2.516-.211.518-.173.994-.68 1.2-1.272a1.896 1.896 0 0 0-.234-1.734c.058-.118.103-.242.138-.362.077-.27.113-.568.113-.856 0-.29-.036-.586-.113-.857a2.094 2.094 0 0 0-.16-.403c.169-.387.107-.82-.003-1.149a3.162 3.162 0 0 0-.488-.9c.054-.153.076-.313.076-.465a1.86 1.86 0 0 0-.253-.912C13.1.757 12.437.28 11.5.28H8c-.605 0-1.07.08-1.466.217a4.823 4.823 0 0 0-.97.485l-.048.029c-.504.308-.999.61-2.068.723C2.682 1.815 2 2.434 2 3.279v4c0 .851.685 1.433 1.357 1.616.849.232 1.574.787 2.132 1.41.56.626.914 1.28 1.039 1.638.199.575.356 1.54.428 2.591z"/>
                </svg>
              </button>비추천
            </div>
          </div>`;
        }
        text +=`
                    <div class="parent">
                        <div class="icon2">
                            <div class="comment-like">
                                <button type="button" class="like-btn">
                                    <svg xmlns="http://www.w3.org/2000/svg" width="17" height="17" style="fill: rgb(148, 155, 160);" class="bi bi-hand-thumbs-up" viewBox="0 0 16 16">
                                        <path d="M8.864.046C7.908-.193 7.02.53 6.956 1.466c-.072 1.051-.23 2.016-.428 2.59-.125.36-.479 1.013-1.04 1.639-.557.623-1.282 1.178-2.131 1.41C2.685 7.288 2 7.87 2 8.72v4.001c0 .845.682 1.464 1.448 1.545 1.07.114 1.564.415 2.068.723l.048.03c.272.165.578.348.97.484.397.136.861.217 1.466.217h3.5c.937 0 1.599-.477 1.934-1.064a1.86 1.86 0 0 0 .254-.912c0-.152-.023-.312-.077-.464.201-.263.38-.578.488-.901.11-.33.172-.762.004-1.149.069-.13.12-.269.159-.403.077-.27.113-.568.113-.857 0-.288-.036-.585-.113-.856a2.144 2.144 0 0 0-.138-.362 1.9 1.9 0 0 0 .234-1.734c-.206-.592-.682-1.1-1.2-1.272-.847-.282-1.803-.276-2.516-.211a9.84 9.84 0 0 0-.443.05 9.365 9.365 0 0 0-.062-4.509A1.38 1.38 0 0 0 9.125.111L8.864.046zM11.5 14.721H8c-.51 0-.863-.069-1.14-.164-.281-.097-.506-.228-.776-.393l-.04-.024c-.555-.339-1.198-.731-2.49-.868-.333-.036-.554-.29-.554-.55V8.72c0-.254.226-.543.62-.65 1.095-.3 1.977-.996 2.614-1.708.635-.71 1.064-1.475 1.238-1.978.243-.7.407-1.768.482-2.85.025-.362.36-.594.667-.518l.262.066c.16.04.258.143.288.255a8.34 8.34 0 0 1-.145 4.725.5.5 0 0 0 .595.644l.003-.001.014-.003.058-.014a8.908 8.908 0 0 1 1.036-.157c.663-.06 1.457-.054 2.11.164.175.058.45.3.57.65.107.308.087.67-.266 1.022l-.353.353.353.354c.043.043.105.141.154.315.048.167.075.37.075.581 0 .212-.027.414-.075.582-.05.174-.111.272-.154.315l-.353.353.353.354c.047.047.109.177.005.488a2.224 2.224 0 0 1-.505.805l-.353.353.353.354c.006.005.041.05.041.17a.866.866 0 0 1-.121.416c-.165.288-.503.56-1.066.56z"></path>
                                    </svg>
                                    <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16" fill="currentColor" style="fill: #1b5192;" class="bi bi-hand-thumbs-up-fill hide" viewBox="0 0 16 16">
                                        <path d="M6.956 1.745C7.021.81 7.908.087 8.864.325l.261.066c.463.116.874.456 1.012.965.22.816.533 2.511.062 4.51a9.84 9.84 0 0 1 .443-.051c.713-.065 1.669-.072 2.516.21.518.173.994.681 1.2 1.273.184.532.16 1.162-.234 1.733.058.119.103.242.138.363.077.27.113.567.113.856 0 .289-.036.586-.113.856-.039.135-.09.273-.16.404.169.387.107.819-.003 1.148a3.163 3.163 0 0 1-.488.901c.054.152.076.312.076.465 0 .305-.089.625-.253.912C13.1 15.522 12.437 16 11.5 16H8c-.605 0-1.07-.081-1.466-.218a4.82 4.82 0 0 1-.97-.484l-.048-.03c-.504-.307-.999-.609-2.068-.722C2.682 14.464 2 13.846 2 13V9c0-.85.685-1.432 1.357-1.615.849-.232 1.574-.787 2.132-1.41.56-.627.914-1.28 1.039-1.639.199-.575.356-1.539.428-2.59z"></path>
                                    </svg>
                                </button>
                                <div class="likeCnt"><p>${r.udCnt}</p></div>
                            </div>
                            <div class="date1">${timeForToday(r.commentDate)}</div>
                        </div>
                    </div>
                </div>`;

    });
    $('#qnaCommentList').html(text);
}

function showError() {
}


// 리플 수정 버튼 처리
$('#qnaCommentList').on('click', '.btn-modify', function () {
    let $content = $(this).closest('.commentAi').find('.Aicontent');
    $content.replaceWith(`
  <div class='modify-box'>
    <textarea class='modify-content'>${$content.text()}</textarea>
    <button type='button' class='modify-content-btn' style="font-family:NanumSquareLight;">수정완료</button>
  </div>
  `);
    $('.dropdown-content2').addClass('none');
});


// 리플 수정 완료 처리
$('#qnaCommentList').on('click', '.modify-content-btn', function () {
    // console.log('modify!!!');
    let commentNumber = $(this).closest('.commentAi').data('num');
    let commentContent = $(this).closest('.modify-box').find('.modify-content').val();
    console.log(commentNumber);
    console.log(commentContent);
    let commentObj = {
        commentNumber : commentNumber,
        commentContent : commentContent
    }
    console.log(commentObj);

    modify(commentObj, function(){
        getList(qnaNumber, showComment, showError);
    }, showError);

});



function modify(commentObj, callback, error){

    $.ajax({
        url : `/qnaComments/${commentObj.commentNumber}`,
        type : 'patch',
        data : JSON.stringify(commentObj),
        contentType : 'application/json; charset=utf-8',
        success : function (result){
            if(callback){
                callback(result);
            }
        },
        error : error
    });
}


// 리플 삭제 버튼 처리
$('#qnaCommentList').on('click', '.btn-remove', function (e) {
    $('.dropdown-content2').addClass('none');

    let commentNumber = $(this).closest('.commentAi').data('num');
    remove(commentNumber, function(){
        getList(qnaNumber, showComment, showError);
    }, showError);

});


function remove(commentNumber, callback, error){
    $.ajax({
        url : `/qnaComments/${commentNumber}`,
        type : `delete`,
        success : function () {
            if(callback){
                callback();
            }
        },
        error : error
    });
}


// 일자
function timeForToday(value){
    // new Date() 현재 날짜와 시간
    const today = new Date();
    const timeValue = new Date(value);

    console.log(today);
    console.log(timeValue);

    // Math.floor()는 소수점을 내림 처리 해준다.
    // getTime()은 1970년 01/01 을 기준으로 지금까지 몇 ms가 지났는지 알려준다.
    const betweenTime = Math.floor((today.getTime() - timeValue.getTime()) / 1000 / 60);

    console.log(betweenTime);

    if(betweenTime < 1) { return "방금 전"; }
    if(betweenTime < 60) {
        return `${betweenTime}분 전`;
    }

    const betweenTimeHour = Math.floor(betweenTime / 60);
    if(betweenTimeHour < 24){
        return `${betweenTimeHour}시간 전`;
    }

    const betweenTimeDay = Math.floor(betweenTime / 60 / 24);
    if(betweenTimeDay < 365){
        return `${betweenTimeDay}일 전`;
    }

    return `${Math.floor(betweenTimeDay / 365)}년 전`;
}



// 커뮤니티 게시글 신고하기 페이지 이동
let reportModal = document.querySelector(".reportModal");
let reportBtn = document.querySelector(".police-btn");

reportBtn.addEventListener("click", function (){
    reportModal.style.display = "flex";
    document.body.style.overflow = "hidden";
    $(".report-btn").show();
    $(".creport-btn").hide();
});

reportModal.addEventListener("click", function (e){
    if ($(e.target).hasClass("reportModal")){
        reportModal.style.display = "none";
        document.body.style.overflow = "unset";

    }
});

// 커뮤니티 게시글 신고하기 버튼 클릭 시 컨펌 및 신고처리
let $reportButton = $('.report-btn');
$reportButton.on("click", function (){
    console.log($('.report-list input:checked').val());

    let result = confirm("정말 신고하시겠습니까?");


    if(result){
        reportAjax();
    }
});

// 커뮤니티 게시글 신고하기 처리
function reportAjax(){
    let qnaNumber = $('.qna-num').val();
    let policeCategory = $('.report-list input:checked').val();

    $.ajax({
        url:'/police/qna',
        type: 'post',
        data: JSON.stringify({boardNumber:qnaNumber, policeCategory:policeCategory}),
        contentType : 'application/json; charset=utf-8',
        success : function (){
            alert("정상적으로 신고처리 되었습니다.")
            location.href = "/qna/list";
        }

    })
}

//
// // 커뮤니티 댓글 신고 =========================================================================
//
// // 커뮤니티 댓글 신고하기 페이지 이동
let commentReportModal = document.querySelector(".reportModal");
let commentReportBtn = document.querySelector(".police-btn");

$('#qnaCommentList').on('click', '.police-btn', function (){
    $(".report-btn").hide();
    $(".creport-btn").show();
    $("#reportCommentNumber").val($(this).closest(".commentAi").find(".comment-num").val());
    $('.reportModal').css({
        display: "flex",
        position: "fixed",
        left: "50%",
        top: "50%",
        transform: "translate(-50%, -50%)",
    });
    $('body').css({
        overflow: "hidden",
    });
    // commentReportModal.style.display = "flex";
    // document.body.style.overflow = "hidden";
});
// commentReportBtn.addEventListener("click", function (){
//     commentReportModal.style.display = "flex";
//     document.body.style.overflow = "hidden";
// });

commentReportModal.addEventListener("click", function (e){
    if ($(e.target).hasClass("reportModal")){
        commentReportModal.style.display = "none";
        document.body.style.overflow = "unset";
    }
});

// 커뮤니티 댓글 신고하기 버튼 클릭 시 컨펌 및 신고처리
let $commentReportButton = $('.creport-btn');
$commentReportButton.on("click", function (){
    console.log($('.report-list input:checked').val());

    let result = confirm("정말 신고하시겠습니까?");


    if(result){
        commentReportAjax();
    }
});

// 커뮤니티 댓글 신고하기 처리
function commentReportAjax(){
    let commentNumber = $('#reportCommentNumber').val();
    console.log(commentNumber);
    let policeCategory = $('.report-list input:checked').val();

    $.ajax({
        url:'/police/qnaComment',
        type: 'post',
        data: JSON.stringify({commentNumber:commentNumber, policeCategory:policeCategory}),
        contentType : 'application/json; charset=utf-8',
        success : function (){
            alert("정상적으로 신고처리 되었습니다.")
            location.href = "/qna/list";
        }

    })
}



//====================================댓글 좋아요, 싫어요 구현 영역

let $commentGoodBtn = $('.comment-good');
let $commentBadBtn = $('.comment-bad');


// 초기에 선택된 버튼이 없도록 설정
$commentGoodBtn.removeClass('selected');
$commentBadBtn.removeClass('selected');

$("#qnaCommentList").on("click", ".comment-good", function () {
    if(session_check()){
        const $button = $(this);
        const isAlreadySelected = $button.hasClass('selected');
        const $comment = $button.closest('.commentAi');
        const commentNumber = $comment.data('num');
        let obj = $button.closest(".commentAi").find(".likeCnt>p");

        if (isAlreadySelected) {
            // 이미 선택된 버튼을 클릭한 경우, 선택 해제
            $button.removeClass('selected');
            $button.find('.bi-hand-thumbs-up-fill').addClass('hide');
            $button.find('.bi-hand-thumbs-up').removeClass('hide');
            fn_comment_good('x', commentNumber); // 좋아요 취소
            obj.text(obj.text()*1-1);
        } else {
            $commentGoodBtn.removeClass('selected');
            $commentBadBtn.removeClass('selected');
            $button.addClass('selected');
            $button.find('.bi-hand-thumbs-up-fill').removeClass('hide');
            $button.find('.bi-hand-thumbs-up').addClass('hide');
            $button.closest('.comment-good').siblings('.comment-bad').find('.bi-hand-thumbs-down-fill').addClass('hide');
            $button.closest('.comment-good').siblings('.comment-bad').find('.bi-hand-thumbs-down').removeClass('hide');
            fn_comment_good('u', commentNumber); // 좋아요 추가
            obj.text(obj.text()*1+1);
        }
    }
});

$("#qnaCommentList").on("click", ".comment-bad", function () {
    if(session_check()){
        const $button = $(this);
        const isAlreadySelected = $button.hasClass('selected');
        const $comment = $button.closest('.commentAi');
        const commentNumber = $comment.data('num');

        if (isAlreadySelected) {
            // 이미 선택된 버튼을 클릭한 경우, 선택 해제
            $button.removeClass('selected');
            $button.find('.bi-hand-thumbs-down-fill').addClass('hide');
            $button.find('.bi-hand-thumbs-down').removeClass('hide');
            fn_comment_bad('x', commentNumber); // 싫어요 취소
        } else {
            $commentGoodBtn.removeClass('selected');
            $commentBadBtn.removeClass('selected');
            $button.addClass('selected');
            $button.find('.bi-hand-thumbs-down-fill').removeClass('hide');
            $button.find('.bi-hand-thumbs-down').addClass('hide');
            if(! $button.closest('.comment-bad').siblings('.comment-good').find('.bi-hand-thumbs-up-fill').hasClass("hide")){
                let obj = $button.closest(".commentAi").find(".likeCnt>p");
                obj.text(obj.text()*1-1);
            }

            $button.closest('.comment-bad').siblings('.comment-good').find('.bi-hand-thumbs-up-fill').addClass('hide');
            $button.closest('.comment-bad').siblings('.comment-good').find('.bi-hand-thumbs-up').removeClass('hide');
            fn_comment_bad('d', commentNumber); // 싫어요 추가
        }
    }
});

function fn_comment_good(commentLikeVal, commentNumber) {
    $.ajax({
        type: commentLikeVal === 'u' ? 'post' : 'delete',
        url: commentLikeVal === 'u' ? '/qnaUds/goodUp' : '/qnaUds/goodDown',
        contentType: 'application/json',
        data: JSON.stringify({
            "commentNumber": commentNumber
        }),
        success: function(data) {
            $('.commentAi[data-num="' + commentNumber + '"] .comment-good').data('udstatus', commentLikeVal);
            console.log($('.commentAi[data-num="' + commentNumber + '"] .comment-good').data('udstatus'));
        }

    });
}

function fn_comment_bad(commentBadVal, commentNumber) {
    $.ajax({
        type: commentBadVal === 'd' ? 'post' : 'delete',
        url: commentBadVal === 'd' ? '/qnaUds/hateUp' : '/qnaUds/hateDown',
        contentType: 'application/json',
        data: JSON.stringify({
            "commentNumber": commentNumber
        }),
        success: function(data) {
            $('.commentAi[data-num="' + commentNumber + '"] .comment-bad').data('udstatus', commentBadVal);
            console.log($('.commentAi[data-num="' + commentNumber + '"] .comment-bad').data('udstatus'));
        }
    });
}

function session_check(){
    if(loginNumber == null){
        alert("로그인 후 이용가능합니다.");
        return false;
    }
    return true;
}


```

</details>

<details>
<summary>qnaWrite.js</summary>

```js
//글자수 실시간 카운팅
$('#count_memo').keyup(function (e){
    var content = $(this).val();
    $('#cnt').html("("+content.length+" / 50)");

    if (content.length > 50){
        alert("최대 50자까지 입력 가능합니다.");
        $(this).val(content.substring(0, 50));
        $('#cnt').html("(50 / 50)");
    }
});


// 태그 필터
const selectBoxElements2 = document.querySelectorAll(".select");

function toggleSelectBox(selectBox) {
    selectBox.classList.toggle("active");
}

function selectOption2(optionElement) {
    const selectBox = optionElement.closest(".select");
    const selectedElement = selectBox.querySelector(".selected-value");
    selectedElement.textContent = optionElement.textContent;
}

selectBoxElements2.forEach((selectBoxElement) => {
    selectBoxElement.addEventListener("click", function (e) {
        console.log("aaaaaaa")
        const targetElement = e.target;
        const isOptionElement = targetElement.classList.contains("option");

        if (isOptionElement) {
            selectOption2(targetElement);
        }

        toggleSelectBox(selectBoxElement);
        if (e.target.classList.contains("option")) {
            $(e.target).closest(".select").find(".arrow").removeClass("arrow-after");
        }

        e.preventDefault();
    });
});

document.addEventListener("click", function (e) {
    const targetElement = e.target;
    const isSelect =
        targetElement.classList.contains("select") ||
        targetElement.closest(".select");

    if (isSelect) {
        return;
    }

    const allSelectBoxElements = document.querySelectorAll(".select");

    allSelectBoxElements.forEach((boxElement) => {
        boxElement.classList.remove("active");
        $(boxElement).find(".arrow").removeClass("arrow-after");
    });
});

// 클릭시 arrow 180도 회전
$(".select").on("click", function (e) {

});

$(".middle-option-box").on("click", ".middle-option", function () {
    let text = $(this).text();

    let tagHtml = `<span class="tag">@${text}</span>`;

    $(".select-tag").append(tagHtml);
});

$(".select-tag").on("click", ".tag", function () {
    $(this).detach();
});

// 나의 관심분야 3가지 카테고리 박스
let $boxes2 = $('.select');

//클릭하면 리스트 div 보기,닫기
$boxes2.on('click', function(){
    if($(this).closest('.select').find('.option-box').hasClass('none')){
        $('.option-box').addClass('none');
        $(this).closest('.select').find('.option-box').toggleClass('none');
    }else{
        $('.option-box').addClass('none');
    }
});

//고른 항목 텍스트 상위로 복사
$('.select').on('click', '.option', function(){
    $(this).closest('.select').find('.selected-value').text($(this).text());
});

//다른 곳 클릭 시 리스트 div 닫기
$("body").on('click', function(e){
    if(!$(e.target).closest('.select').hasClass('select')){
        $boxes2.each((i, box) => {$(box).find('.option-box').addClass('none');});
    }
});

//3차 카테고리 선택 시 태그 추가(최대 3개)
$(".third-job-box").on("click", ".option", function () {
    let text = $(this).text();
    let val = $(this).val();

    let existingTags = $(".select-tag .tag");
    if (existingTags.length >= 10) { return; }

    for(let i=0; i<existingTags.length; i++){
        if(existingTags.eq(i).text() == '@' + text){
            return;
        }
    }

    let tagHtml = `<div class="tag" data-value="${val}">@${text}</div>`;
    // <input type="hidden" value="${val}" name="subNumber"/>

    $(".select-tag").append(tagHtml);
});

$(".select-tag").on("click", ".tag", function () {
    $(this).detach();
});


// 1, 2, 3차 카테고리 별 항목 띄우기

// 1차 카테고리
// let $category = $(".first-option-box");
// 2차 카테고리
let $jobBox2 = $(document.querySelector('.second-job-box'));
// 3차 카테고리
let $depBox2 = $(".third-job-box");

$(".option").on("click", function () {
    let text = "";
    $jobBox2.html(text);
    let ss = $(this).val();
    if($(this).val() == "1"){
        $.ajax({
            url: "/category/categoryJ",
            type: "get",
            data: {mainCode: ss},
            dataType : 'json',
            success: function (result) {
                text = makeMiddleCate(result);
            },
        });
    }
    if($(this).val() == "2"){
        $.ajax({
            url: "/category/categoryH",
            type: "get",
            data: {mainCode: ss},
            dataType : 'json',
            success: function (result) {
                text = makeMiddleCate(result);
            },
        });
    }
    $jobBox2.eq(0).html(text);
});

$(".second-job-box").on("click", ".option", function () {
    let text = "";
    $depBox2.html(text)
    let ss = $(this).val();
    $.ajax({
        url : '/category/subCategory',
        type : 'get',
        data : { mainCode : ss },
        dataType : 'json',
        success : function (result) {
            let text2 = '';
            result.forEach(r => {
                text2 +=`
                    <li class="option" value="${r.subNumber}">${r.subName}</li>
                    `;
            });
            $('.third-job-box').html(text2);
        }
    });
    $depBox2.html(text);
});

// 2, 3차 카테고리 선택 시 항목 띄어주는 함수

function makeMiddleCate(result) {
    let text2 = '';

    result.forEach(r => {
        text2 += `
        <li class="option" value="${r.mainCode}">${r.mainName}</li>
        `;
    });
    $('.second-job-box').html(text2);

    return text2;
}

$('.writeOk').on('click', function(){
    let $tagList = $('.tag')

    if($tagList.length == 0){
        alert("카테고리를 선택 후 작성해주세요");
        return false;
    }


    let valueList = [];
    $tagList.each((i, tag) => {
        valueList.push($(tag).data('value'));

    });
    console.log(valueList)

    let input = '';

    valueList.forEach(value => {
        input += `<input type="hidden" value="${value}" name="subList">`;
    });

    $('.qna-form').append(input);


    $('.qna-form').submit();
})
```

</details>

# **🎥view**

<details>
<summary>qna 리스트</summary>

![스크린샷 2023-08-07 182817](https://github.com/truelovekis/NewLightProject/assets/126245385/660be62f-aa2a-45cf-9e5c-2918bf725453)
qna 리스트

![스크린샷 2023-08-07 183012](https://github.com/truelovekis/NewLightProject/assets/126245385/3f613bf4-e06e-4877-8eff-7e9a25880585)
태그 선택 시 나오는 리스트

</details>

<details>
<summary>qna 작성</summary>

![스크린샷 2023-08-07 183129](https://github.com/truelovekis/NewLightProject/assets/126245385/2616048e-8a8c-4a2f-b518-54771862a237)
태그 선택후 작성

</details>

<details>
<summary>qna 상세</summary>

![스크린샷 2023-08-07 183205](https://github.com/truelovekis/NewLightProject/assets/126245385/9cff0188-a6c3-419e-834d-8a9ec41df352)

![스크린샷 2023-08-07 183900](https://github.com/truelovekis/NewLightProject/assets/126245385/c2fa8e77-5602-44f1-a71b-0824059154a5)

인증된 태그를 가지고 있는 멘토만 답변 작성 가능

</details>


# **gif**  ![ThumbsUpالإبهامGIF](https://github.com/truelovekis/winwin/assets/126245385/b5807f41-3725-443d-93ac-394cdc58fecd)

<details>
<summary>qna 전체 흐름도</summary>

<img src="https://github.com/truelovekis/NewLightProject/assets/126245385/b4ea223e-71d3-4e0d-b227-e420cc54619a" width="600px"/>

</details>
