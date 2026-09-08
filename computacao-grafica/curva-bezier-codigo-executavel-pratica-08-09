#ifdef __APPLE__
#include <glut.h>
#elif _WIN32
#include <GL/glut.h>
#else
#include <GL/glut.h>
#endif

#include <stdlib.h>
#include <math.h>

/*  Set initial size of the display window.  */
GLsizei winWidth = 600, winHeight = 600;

/*  Set size of world-coordinate clipping window.  */
GLfloat xwcMin = -50.0, xwcMax = 50.0;
GLfloat ywcMin = -50.0, ywcMax = 50.0;

/*  NOVO: Variável global para identificar a transformação selecionada  */
int transformation = 0; // 0: original, 1: translação, 2: escala, 3: rotação

class wcPt3D {
public:
    GLfloat x, y, z;
};

void init(void) {
    /*  Set color of display window to white.  */
    glClearColor(1.0, 1.0, 1.0, 0.0);
}

void plotPoint(wcPt3D bezCurvePt) {
    glBegin(GL_POINTS);
    { glVertex2f(bezCurvePt.x, bezCurvePt.y); }
    glEnd();
}

/*  Compute binomial coefficients C for given value of n.  */
void binomialCoeffs(GLint n, GLint* C) {
    GLint k, j;

    for (k = 0; k <= n; k++) {
        /*  Compute n!/(k!(n - k)!).  */
        C[k] = 1;
        for (j = n; j >= k + 1; j--) C[k] *= j;
        for (j = n - k; j >= 2; j--) C[k] /= j;
    }
}

void computeBezPt(GLfloat u, wcPt3D* bezPt, GLint nCtrlPts, wcPt3D* ctrlPts,
    GLint* C) {
    GLint k, n = nCtrlPts - 1;
    GLfloat bezBlendFcn;

    bezPt->x = bezPt->y = bezPt->z = 0.0;

    /*  Compute blending functions and blend control points. */
    for (k = 0; k < nCtrlPts; k++) {
        bezBlendFcn = C[k] * pow(u, k) * pow(1 - u, n - k);
        bezPt->x += ctrlPts[k].x * bezBlendFcn;
        bezPt->y += ctrlPts[k].y * bezBlendFcn;
        bezPt->z += ctrlPts[k].z * bezBlendFcn;
    }
}

void bezier(wcPt3D* ctrlPts, GLint nCtrlPts, GLint nBezCurvePts) {
    wcPt3D bezCurvePt;
    GLfloat u;
    GLint* C, k;

    /*  Allocate space for binomial coefficients  */
    C = new GLint[nCtrlPts];

    binomialCoeffs(nCtrlPts - 1, C);
    for (k = 0; k <= nBezCurvePts; k++) {
        u = GLfloat(k) / GLfloat(nBezCurvePts);
        computeBezPt(u, &bezCurvePt, nCtrlPts, ctrlPts, C);
        plotPoint(bezCurvePt);
    }
    delete[] C;
}

void drawAxes(void) {
    glBegin(GL_LINES);

    // Eixo X — verde
    glColor3f(0.0, 1.0, 0.0);
    glVertex2f(xwcMin, 0.0);
    glVertex2f(xwcMax, 0.0);

    // Eixo Y — azul
    glColor3f(0.0, 0.0, 1.0);
    glVertex2f(0.0, ywcMin);
    glVertex2f(0.0, ywcMax);

    glEnd();
}

void translateCurve(GLfloat tx, GLfloat ty) {
    glTranslatef(tx, ty, 0.0);
}

void scaleCurve(GLfloat sx, GLfloat sy) {
    glScalef(sx, sy, 1.0);
}

void rotateCurve(GLfloat angle) {
    glRotatef(angle, 0.0, 0.0, 1.0);
}

void keyboardFcn(unsigned char key, int x, int y) {
    switch (key) {
    case 't':
    case 'T':
        transformation = 1; // Translação
        break;
    case 's':
    case 'S':
        transformation = 2; // Escala
        break;
    case 'r':
    case 'R':
        transformation = 3; // Rotação
        break;
    case 27: // ESC
        transformation = 0; // Original
        break;
    }
    glutPostRedisplay(); // Solicita nova renderização
}

void displayFcn(void) {
    GLint nCtrlPts = 4, nBezCurvePts = 1000;

    wcPt3D ctrlPts[4] = {
                    {-30.0, -30.0, 0.0},
                    {-5.0,  30.0, 0.0},
                    { 5.0,  30.0, 0.0},
                    { 30.0, -30.0, 0.0}
    };

    //  Limpar a tela.
    glClear(GL_COLOR_BUFFER_BIT);

    //Desenhar os eixos coordenados 
    drawAxes();

    glPointSize(4);

    // Desenhar o polígono regular de 12 lados
    int numSides = 12;
    GLfloat radius = 25.0;

    //  Contorno do polígono
    glColor3f(1.0, 0.0, 0.0);
    glBegin(GL_LINE_LOOP);
    for (int i = 0; i < numSides; i++) {
        GLfloat theta = 2.0 * 3.14159265f * float(i) / float(numSides);
        glVertex2f(radius * cosf(theta), radius * sinf(theta));
    }
    glEnd();

    // Preencher o polígono 
    glColor3f(0.1, 0.1, 0.1);
    glBegin(GL_POLYGON);
    for (int i = 0; i < numSides; i++) {
        GLfloat theta = 2.0 * 3.14159265f * float(i) / float(numSides);
        glVertex2f(radius * cosf(theta), radius * sinf(theta));
    }
    glEnd();

    //  Desenhar a curva de Bézier original p/ verm,lho
    glColor3f(1.0, 0.0, 0.0);
    bezier(ctrlPts, nCtrlPts, nBezCurvePts);

    // Verificar transformação, aplicar com matriz e desenhar curva transformada 
    if (transformation != 0) {
        glPushMatrix(); // Aplicar transformação utilizando a matriz do OpenGL

        if (transformation == 1) {
            translateCurve(15.0, 10.0);
        }
        else if (transformation == 2) {
            scaleCurve(1.5, 1.5);
        }
        else if (transformation == 3) {
            rotateCurve(45.0);
        }

        glColor3f(1.0, 1.0, 0.0); //  Desenhar a curva transformada 
        bezier(ctrlPts, nCtrlPts, nBezCurvePts);

        glPopMatrix(); // Restaurar a matriz com glPopMatrix().
    }

    //  Finalizar a renderização.
    glFlush();
}

void winReshapeFcn(GLint newWidth, GLint newHeight) {
    /*  Maintain an aspect ratio of 1.0.  */
    glViewport(0, 0, newHeight, newHeight);

    glMatrixMode(GL_PROJECTION);
    glLoadIdentity();

    gluOrtho2D(xwcMin, xwcMax, ywcMin, ywcMax);

    glClear(GL_COLOR_BUFFER_BIT);
}

int main(int argc, char** argv) {
    glutInit(&argc, argv);
    glutInitDisplayMode(GLUT_SINGLE | GLUT_RGB);
    glutInitWindowPosition(50, 50);
    glutInitWindowSize(winWidth, winHeight);
    glutCreateWindow("Transformacoes Geometricas - Curva de Bezier");

    init();
    glutDisplayFunc(displayFcn);
    glutReshapeFunc(winReshapeFcn);

    glutKeyboardFunc(keyboardFcn);

    glutMainLoop();
    return 0;
}
